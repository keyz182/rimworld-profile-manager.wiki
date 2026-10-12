# How it works

This section is for modders and developers. It explains what RimWorld Profile Manager (rwpm) does between a click on Play and the game's main menu. For how to use the app, see [[Home]], [[Profiles]] and [[Play from Steam]].

Pages in this section:

- [[How it works]] (this page): the big picture.
- [[Profiles and isolation]]: what a profile is, and how LIVE and OFFLINE differ.
- [[Doorstop and the payload]]: how OFFLINE profiles get their own Mods folder.
- [[RimWorld startup]]: the parts of the game's startup that rwpm depends on.
- [[Packaging and platforms]]: builds, Flatpak, AppImage, the Windows installer and RimSort.

## The short version

rwpm never patches the game and never edits files in the Steam folders. There is one exception: on Windows, with your consent, it adds UnityDoorstop's `winhttp.dll` beside `RimWorldWin64.exe`. <!-- SPEC.md:12 -->

Every profile is a folder. rwpm gives the game two launch arguments that point at that folder:

| Argument | Effect |
|---|---|
| `-savedatafolder=<profile>/SaveData` | Saves, `Config/` (incl. `ModsConfig.xml` and mod settings) go to the profile. <!-- SPEC.md:13 --> |
| `-logFile <profile>/Player.log` | Unity writes the log to the profile. <!-- SPEC.md:13; crates/rwpm-core/src/launch.rs:125-128 --> |

That is all a **LIVE** profile needs. <!-- SPEC.md:16 -->

An **OFFLINE** profile also has its own `Mods/` folder of frozen copies. The game has no launch flag for its mods folder (R3). <!-- SPEC.md:61 --> So rwpm loads a small C# payload through UnityDoorstop. The payload sets the game's private `Verse.GenFilePaths.modsFolderPath` field to `<profile>/Mods` before the game reads it. <!-- SPEC.md:14; payload/Rwpm.Payload/Entrypoint.cs:173-201 -->

## Every launch goes through `rwpm run`

All launch paths use one command. <!-- SPEC.md:21 -->

```
rwpm run [--from rimsort] <profile-id> -- <game exe> [args…]
```

<!-- crates/rwpm/src/run.rs:29 -->

| Started from | What calls `rwpm run` |
|---|---|
| The app's Play button | The GUI spawns `rwpm run <id> -- <game>` with `RWPM_GUARD_CHOICE=launch` and `RWPM_STARTED_BY=app`. <!-- crates/rwpm/src/gui/update.rs:499-520 --> |
| Steam | The launch options line `'<rwpm>' run <id> -- %command%`. <!-- crates/rwpm-core/src/rimsort.rs:215-217 --> |
| RimSort | The instance's `run_args`: `'<rwpm>' run --from rimsort <id> -- %command%`. <!-- crates/rwpm-core/src/rimsort.rs:221-228 --> |

The form is compatible with Steam's and RimSort's `%command%`. <!-- SPEC.md:45 -->

The profile id is the profile's folder name, not its display name. It is a slug of the first name (`[a-z0-9-]`, at most 40 characters, `-N` on collision; `default` is reserved). Rename changes only the display name, so launch lines stay valid. <!-- SPEC.md:45; SPEC.md:102; crates/rwpm-core/src/profile/id.rs:8-10 -->

## End-to-end flow

```mermaid
sequenceDiagram
    participant L as GUI / Steam / RimSort
    participant R as rwpm run
    participant G as RimWorld (Unity player)
    participant D as UnityDoorstop
    participant P as Rwpm.Payload.dll

    L->>R: rwpm run <id> -- %command%
    R->>R: decide started_by, take run.lock
    R->>R: refuse if any RimWorld is running
    alt OFFLINE
        R->>R: pre-launch guard (unfrozen mods?)
    end
    R->>R: build launch plan (args, env, cwd, argv[0])
    R->>G: spawn game, write last-run.toml (started)
    alt OFFLINE
        G->>D: Mono init (LD_PRELOAD or winhttp.dll)
        D->>P: Doorstop.Entrypoint.Start()
        P->>P: clear DOORSTOP_INITIALIZED / DOORSTOP_DISABLE
        P->>G: set GenFilePaths.modsFolderPath = <profile>/Mods
    end
    G->>G: load mods, run
    opt In-game Restart
        G->>G: re-exec argv[0] with same args and env
    end
    G-->>R: game exits
    R->>R: wait until no RimWorld process is left
    R->>R: write last-run.toml (exit code), release run.lock
```

Step by step, as `rwpm run` does it (`crates/rwpm/src/run.rs`):

1. **Who started it.** `started_by` is decided first, before rwpm changes its own environment. The first match wins: `RWPM_STARTED_BY=app` gives `app`; `--from rimsort` gives `rimsort`; `SteamGameId` or `SteamAppId` set gives `steam`; else `other`. <!-- crates/rwpm-core/src/profile/last_run.rs:101-111; crates/rwpm/src/run.rs:95 -->
2. **Lock.** rwpm takes an exclusive OS lock on `<app data>/run.lock`. A second `rwpm run` exits with code 75. <!-- crates/rwpm/src/run.rs:217-238; crates/rwpm-core/src/paths.rs:90-92 -->
3. **Busy check.** If any `RimWorldLinux` or `RimWorldWin64.exe` process is alive, the launch is refused. Two profiles never run at once. <!-- crates/rwpm/src/run.rs:135-139; crates/rwpm-core/src/profile/running.rs:38-50 -->
4. **Guard (OFFLINE only).** If active mods are not frozen in the profile, a small native dialog asks what to do. See [[Profiles and isolation]]. <!-- crates/rwpm/src/run.rs:140-144 -->
5. **Windows loader check (Windows OFFLINE only).** rwpm checks `winhttp.dll` in the game folder. See [[Doorstop and the payload]]. <!-- crates/rwpm/src/run.rs:146-148 -->
6. **Launch plan.** `rwpm_core::launch::build` turns profile + `%command%` + OS into a program, args, working directory, argv[0], env to set and env to remove. It is a pure function; spawning happens in `rwpm run`. <!-- crates/rwpm-core/src/launch.rs:1-2, 66-77, 96-130 -->
7. **Spawn.** The game starts. rwpm writes `last-run.toml` with outcome `ok` and no exit code, so the GUI can show that the game started. <!-- crates/rwpm/src/run.rs:163-165 -->
8. **Wait.** rwpm waits for its child. It then polls once a second until no RimWorld process is left. This covers the in-game Restart, whose child starts before the parent quits. <!-- crates/rwpm/src/run.rs:166-170 -->
9. **Record.** `last-run.toml` is written again with the exit code. rwpm exits with the code of the process it spawned. The lock is released when rwpm exits. <!-- crates/rwpm/src/run.rs:107-110 -->

Refused and failed attempts are also recorded, with a plain-words reason. A failed write of `last-run.toml` never blocks a launch. <!-- SPEC.md:115; crates/rwpm/src/run.rs:62-79, 111-122 -->

### What the launch plan contains

| Item | LIVE | OFFLINE |
|---|---|---|
| `SteamAppId=294100` in env | yes | yes <!-- crates/rwpm-core/src/launch.rs:116-117 --> |
| Incoming `-savedatafolder=` / `-logFile <x>` | removed | removed <!-- crates/rwpm-core/src/launch.rs:176-194 --> |
| `-savedatafolder=<profile>/SaveData` | yes (not for Default) | yes <!-- crates/rwpm-core/src/launch.rs:122-123 --> |
| `-logFile <profile>/Player.log` | yes (not for Default) | yes <!-- crates/rwpm-core/src/launch.rs:124-128 --> |
| `RWPM_MODS_DIR`, `RWPM_PAYLOAD_LOG` | no | yes <!-- crates/rwpm-core/src/launch.rs:209-210 --> |
| Remove `DOORSTOP_INITIALIZED`, `DOORSTOP_DISABLE` | no | yes <!-- crates/rwpm-core/src/launch.rs:207-208 --> |
| Linux: `LD_PRELOAD`, `DOORSTOP_ENABLED`, `DOORSTOP_TARGET_ASSEMBLY` | no | yes <!-- crates/rwpm-core/src/launch.rs:237-255 --> |
| Windows: `--doorstop-enabled true --doorstop-target-assembly <dll>` | no | yes <!-- crates/rwpm-core/src/launch.rs:226-232 --> |
| Linux: argv[0] = rwpm, `RWPM_RESTART`, `RWPM_GAME_EXE` | no | yes <!-- crates/rwpm-core/src/launch.rs:217-223 --> |

If the payload or `libdoorstop.so` is missing, an OFFLINE build fails before anything starts. It never falls back to a LIVE launch. <!-- crates/rwpm-core/src/launch.rs:206, 242, 726-741 -->

## One binary, three modes

The `rwpm` binary decides its mode from its arguments and environment. <!-- crates/rwpm/src/main.rs:19-43 -->

| Invocation | Mode |
|---|---|
| no arguments | GUI (iced) |
| `run …` | launch wrapper |
| `--version`, `-V` | print version |
| `RWPM_RESTART` set and first arg is not a subcommand | restart trampoline (Linux OFFLINE) <!-- crates/rwpm/src/restart.rs:18-26 --> |

On Windows the binary is built as a GUI program, so it opens no console window. Problems from `rwpm run` go to `<profile>/rwpm.log`. <!-- crates/rwpm/src/main.rs:3-6 -->

## Crate layout

| Crate | Role |
|---|---|
| `rwpm-core` (lib) | All logic. Profiles, launch plans, mod index, discovery, consent, RimSort export, Windows loader, Flatpak and AppImage support. <!-- SPEC.md:7; crates/rwpm-core/src/lib.rs:1-19 --> |
| `rwpm` (bin) | Thin front ends: the iced 0.14 GUI (`gui/`), `rwpm run` (`run.rs`), the OFFLINE guard dialog (`guard.rs`) and the restart trampoline (`restart.rs`). <!-- crates/rwpm/src/main.rs:8-11; crates/rwpm/Cargo.toml --> |
| `payload/Rwpm.Payload` (C#) | `Rwpm.Payload.dll`, net48, entry `Doorstop.Entrypoint.Start`, no game references. <!-- SPEC.md:53; payload/Rwpm.Payload/Rwpm.Payload.csproj:3-7 --> |
| `vendor/unitydoorstop/4.5.0` | Upstream UnityDoorstop binaries (`libdoorstop.so`, `winhttp.dll`), checksummed, with the LGPL-2.1 licence. <!-- vendor/unitydoorstop/4.5.0/SHA256SUMS; scripts/package.sh:80-84 --> |

Main `rwpm-core` modules:

| Module | Job |
|---|---|
| `launch` | Builds the launch plan. Pure. |
| `profile` | Store, `profile.toml`, ids, OFFLINE freeze (`offline`), guard, health, mod list, `last-run.toml`, running-game detection, Profiles folder Move (`relocate`), Copy settings. |
| `mods` | Reads `ModsConfig.xml` and indexes installed mods by packageId (R1). |
| `discovery` | Finds Steam, the game and the workshop folder (read only). |
| `winhttp` | Windows loader: inspect, install, remove, foreign-dll detection. |
| `consent` | Records consent for writes outside the tool's folders. |
| `rimsort` | RimSort instance export and launch lines. |
| `flatpak`, `appimage`, `paths` | Layout and launcher-copy logic. |

<!-- crates/rwpm-core/src/lib.rs:5-18 -->

## Where data lives

| What | Linux | Windows |
|---|---|---|
| App data (`<app data>`) | `~/.local/share/RimWorld Profile Manager` | `%LOCALAPPDATA%\RimWorld Profile Manager` |
| Profiles root (default) | `<app data>/profiles` | `<app data>\profiles` |
| Default profile (game's own dir) | `~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios` | `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios` |

<!-- SPEC.md:51-52; crates/rwpm-core/src/paths.rs:71-106 -->

With Flatpak Steam, the Linux paths move under `~/.var/app/com.valvesoftware.Steam` (`data/…` and `config/unity3d/…`). See [[Packaging and platforms]]. <!-- crates/rwpm-core/src/paths.rs:58-64 -->

Files in `<app data>`:

| File | Purpose |
|---|---|
| `settings.toml` | `schema`, `profiles_root`, `game_dir`, `steam_dir`, `setup_done`. <!-- SPEC.md:48; crates/rwpm-core/src/settings.rs:16-29 --> |
| `run.lock` | Held by `rwpm run` while its game runs; also taken by Profiles folder Move. <!-- crates/rwpm-core/src/paths.rs:89-92; crates/rwpm-core/src/profile/relocate.rs:180-195 --> |
| `consent.toml` | Recorded consent (RimSort settings, Windows `winhttp.dll`). <!-- crates/rwpm-core/src/consent.rs:4, 10 --> |
| `installs.toml` | SHA-256 of each `winhttp.dll` rwpm installed. <!-- crates/rwpm-core/src/winhttp.rs:19, 66-78 --> |
| `backups/rimsort/settings-<time>.json` | Copy of RimSort's `settings.json` before each export. <!-- crates/rwpm/src/gui/update.rs:564; crates/rwpm-core/src/rimsort.rs:310-323 --> |
| `bin/` | Launcher copy (Flatpak Steam or AppImage only). <!-- SPEC.md:54 --> |

Files in each profile folder `<profiles root>/<profile-id>/`:

| Path | Purpose |
|---|---|
| `profile.toml` | `schema = 1`, `name`, `mode`, `[[frozen_mods]]`. <!-- SPEC.md:47; crates/rwpm-core/src/profile/file.rs:27-45 --> |
| `SaveData/` | The game's save-data root for this profile. |
| `Mods/` | Frozen mod copies (OFFLINE only). |
| `Player.log` | Unity log. |
| `payload.log` | Payload log (OFFLINE). <!-- crates/rwpm-core/src/launch.rs:22, 209 --> |
| `last-run.toml` | Last launch attempt. |
| `rwpm.log` | Guard decisions and `rwpm run` problems. <!-- crates/rwpm/src/guard.rs:4-5, 20 --> |

<!-- SPEC.md:50 -->

## Things rwpm does not do

- It does not call the Steam Workshop API or steamcmd. <!-- SPEC.md:12 -->
- It does not edit the load order or `activeMods`. RimSort or the in-game mod menu own that. The OFFLINE guard's "Turn off" is the one exception, and it only removes ids the player chose to drop. <!-- SPEC.md:11; crates/rwpm-core/src/profile/guard.rs:178-187 -->
- It does not ship Harmony. <!-- SPEC.md:14 -->
- macOS is not supported in v1. <!-- SPEC.md:8 -->
