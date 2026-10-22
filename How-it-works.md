# How it works

This section is for modders and developers. It explains what RimWorld Profile Manager (rwpm) does between a click on Play and the game's main menu. For how to use the app, see [[Home]], [[Profiles]] and [[Play from Steam]].

Pages in this section:

- [[How it works]] (this page): the big picture.
- [[Profiles and isolation]]: what a profile is, and how LIVE and OFFLINE differ.
- [[Doorstop and the payload]]: how OFFLINE profiles get their own Mods folder.
- [[RimWorld startup]]: the parts of the game's startup that rwpm depends on.
- [[Packaging and platforms]]: builds, Flatpak, AppImage, the Windows installer and RimSort.
- [[Backup files]]: the `.rimrim` backup file, the checks that restore makes, and how the file type is registered.

## The short version

rwpm never patches the game and never edits files in the Steam folders. There is one exception: on Windows, with your consent, it adds UnityDoorstop's `winhttp.dll` beside `RimWorldWin64.exe`. This applies to RimWorld 1.6 only. RimWorld 1.7 never gets the dll.

### Two engines

RimWorld 1.6 runs on Unity (Mono). RimWorld 1.7 (Steam's `unstable` branch) runs on Waylith, a CoreCLR (.NET 10) engine with no Unity and no Mono. rwpm finds the engine of each launch target: a `Waylith.dll` beside the game program means Waylith. The launch, the log path and the mods redirect follow the engine. 1.6 behaviour does not change. See [[RimWorld 1.7]].

Every profile is a folder. rwpm gives the game launch arguments that point at that folder:

| Argument | Effect |
|---|---|
| `-savedatafolder=<profile>/SaveData` | Saves, `Config/` (incl. `ModsConfig.xml` and mod settings) go to the profile. Both engines. |
| `-logFile <profile>/Player.log` | Unity writes the log to the profile. 1.6 only. |

On 1.7, the engine ignores `-logFile`. rwpm moves the log with a startup hook instead: `<profile>/Logs/Player.log`.

That is all a **LIVE** profile needs.

An **OFFLINE** profile also has its own `Mods/` folder of frozen copies. The game has no launch flag for its mods folder. So rwpm loads a small C# payload into the game. The payload sets the game's private `Verse.GenFilePaths.modsFolderPath` field to `<profile>/Mods` before the game reads it. On 1.6, UnityDoorstop loads `Rwpm.Payload.dll`. On 1.7, the .NET runtime loads `Rwpm.Payload.Hook.dll` as a startup hook (`DOTNET_STARTUP_HOOKS`). Both share the same redirect code.

## Every launch goes through `rwpm run`

All launch paths use one command.

```
rwpm run [--from rimsort] <profile-id> -- <game exe> [args…]
```

<!-- crates/rwpm/src/run.rs:29 -->

| Started from | What calls `rwpm run` |
|---|---|
| The app's Play button | The GUI spawns `rwpm run <id> -- <game>` with `RWPM_GUARD_CHOICE=launch` and `RWPM_STARTED_BY=app`. <!-- crates/rwpm/src/gui/update.rs:499-520 --> |
| Steam | The launch options line `'<rwpm>' run <id> -- %command%`. <!-- crates/rwpm-core/src/rimsort.rs:215-217 --> |
| RimSort | The instance's `run_args`: `'<rwpm>' run --from rimsort <id> -- %command%`. <!-- crates/rwpm-core/src/rimsort.rs:221-228 --> |

The form is compatible with Steam's and RimSort's `%command%`.

The profile id is the profile's folder name, not its display name. It is a slug of the first name (`[a-z0-9-]`, at most 40 characters, `-N` on collision; `default` is reserved). Rename changes only the display name, so launch lines stay valid.

## End-to-end flow

The diagram shows a 1.6 (Unity) launch. On 1.7, the OFFLINE step is different: the .NET runtime runs `Rwpm.Payload.Hook.dll` before the game's `Main`, and no Doorstop is used. See [[Doorstop and the payload]].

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
3. **Busy check.** If any `RimWorldLinux`, `RimWorldWin64.exe`, `RimWorld` or `RimWorld.exe` process is alive, the launch is refused. Two profiles never run at once. <!-- crates/rwpm/src/run.rs:136; crates/rwpm-core/src/profile/running.rs:36-44 -->
4. **Guard (OFFLINE only).** If active mods are not frozen in the profile, a small native dialog asks what to do. See [[Profiles and isolation]]. <!-- crates/rwpm/src/run.rs:140-144 -->
5. **Windows loader check (Windows OFFLINE on 1.6 only).** rwpm finds the engine of the game program. For Unity, it checks `winhttp.dll` in the game folder. 1.7 skips this check. See [[Doorstop and the payload]].
6. **Launch plan.** `rwpm_core::launch::build` turns profile + `%command%` + OS into a program, args, working directory, argv[0], env to set and env to remove. It is a pure function; spawning happens in `rwpm run`. <!-- crates/rwpm-core/src/launch.rs:1-2, 66-77, 96-130 -->
7. **Spawn.** The game starts. rwpm writes `last-run.toml` with outcome `ok` and no exit code, so the GUI can show that the game started. <!-- crates/rwpm/src/run.rs:163-165 -->
8. **Wait.** rwpm waits for its child. It then polls once a second until no RimWorld process is left. This covers the in-game Restart, whose child starts before the parent quits. On 1.7 it also covers the detached replacement process that the Restart starts. <!-- crates/rwpm/src/run.rs:170-174 -->
9. **Record.** `last-run.toml` is written again with the exit code. rwpm exits with the code of the process it spawned. The lock is released when rwpm exits. <!-- crates/rwpm/src/run.rs:107-110 -->

Refused and failed attempts are also recorded, with a plain-words reason. A failed write of `last-run.toml` never blocks a launch.

### What the launch plan contains

RimWorld 1.6 (Unity):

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

RimWorld 1.7 (Waylith). Steam's wrapper chain stays as given, because the env passes through it. There is no Doorstop, no `LD_PRELOAD`, no restart trampoline and no `-logFile`.

| Item | LIVE | OFFLINE |
|---|---|---|
| `SteamAppId=294100` in env | yes | yes <!-- crates/rwpm-core/src/launch.rs:208 --> |
| Incoming `-savedatafolder=` / `-logFile <x>` | removed | removed <!-- crates/rwpm-core/src/launch.rs:202 --> |
| `-savedatafolder=<profile>/SaveData` | yes (not for Default) | yes <!-- crates/rwpm-core/src/launch.rs:213 --> |
| `DOTNET_STARTUP_HOOKS` = `Rwpm.Payload.Hook.dll`, prepended to any existing value (`:` on Linux, `;` on Windows) | yes (not for Default) | yes <!-- crates/rwpm-core/src/launch.rs:228, 247-248 --> |
| `RWPM_LOG_DIR=<profile>`, `RWPM_PAYLOAD_LOG` | yes (not for Default) | yes <!-- crates/rwpm-core/src/launch.rs:245-246 --> |
| `RWPM_MODS_DIR` | no | yes <!-- crates/rwpm-core/src/launch.rs:236-241 --> |

If the hook file is missing, an OFFLINE launch is refused. A LIVE launch still starts without the hook, and its log then goes to Default's `Logs/` folder.

## One binary, several modes

The `rwpm` binary decides its mode from its arguments and environment. <!-- crates/rwpm/src/main.rs:70-96 -->

| Invocation | Mode |
|---|---|
| no arguments | GUI (iced) |
| `<file>.rimrim`, `<file>.rimpack` (an existing file) | GUI, with that file to open (see below) |
| `run …` | launch wrapper |
| `mcp` | MCP server on standard input and output (see [[MCP]]) <!-- crates/rwpm/src/mcp/mod.rs --> |
| `--version`, `-V` | print version |
| `--help`, `-h` | print the usage |
| `RWPM_RESTART` set and first arg is not a subcommand | restart trampoline (Linux OFFLINE, 1.6) <!-- crates/rwpm/src/restart.rs:18-26 --> |

On Windows the binary is built as a GUI program, so it opens no console window. Problems from `rwpm run` go to `<profile>/rwpm.log`. <!-- crates/rwpm/src/main.rs:3-6 -->

## One window per user

Only one GUI window runs per user. A later launch hands what it was asked to do to the open window and exits: come to the front, or open a `.rimrim` or `.rimpack` file. The code is in `instance.rs`. <!-- crates/rwpm/src/main.rs:50; crates/rwpm/src/instance.rs -->

| Part | How it works |
|---|---|
| Socket | A Unix socket at `$XDG_RUNTIME_DIR/rwpm.sock` (the app's data folder when that is not set), or on Windows the named pipe `rwpm-<USERNAME>`. <!-- crates/rwpm/src/instance.rs:93 --> |
| Request | One line: `focus`, or `open<TAB><absolute path>`. A path with a line break is not sent. The window answers `ok` once it has queued the request. A launch waits 2 seconds for that answer. <!-- crates/rwpm/src/instance.rs:118 --> |
| Checks | The window runs the same checks as for a command-line file: the path must be absolute and name an existing `.rimrim` or `.rimpack` file. A line is at most 8192 bytes. |
| Claim | A launch first tries to hand over. If nobody answers, it takes the socket and becomes the window. If it loses a race for the socket, a second pass finds the winner. <!-- crates/rwpm/src/instance.rs:188 --> |
| Stale socket | A socket file that nobody answers on for 300 ms is the leftover of a crash. It is replaced. A clean exit removes the file, so the next launch does not wait. <!-- crates/rwpm/src/instance.rs:55,150,259 --> |
| Busy window | The window raises itself. It opens the file only if first-run setup, a dialog and a job are all absent. Otherwise it keeps its work and shows a notice. <!-- crates/rwpm/src/gui/handoff.rs:12-28 --> |
| After an update | `self_update::spawn` sets `RWPM_AFTER_UPDATE=1` on the new app. The old window is still closing and still holds the socket, so the new app does not hand over to it. It asks for the socket again every second until the old window is gone. <!-- crates/rwpm-core/src/self_update.rs:254-257; crates/rwpm/src/instance.rs:248 --> |

If anything here fails, the launch opens a window, as it did before this feature. The Windows pipe uses the default security of a named pipe, so another user on the same computer could reach it. rwpm is a single-user desktop tool, and the worst case is a confirmation question in the window. This risk is accepted.

## Crate layout

| Crate | Role |
|---|---|
| `rwpm-core` (lib) | All logic. Profiles, launch plans, mod index, discovery, consent, RimSort export, Windows loader, Flatpak and AppImage support. |
| `rwpm` (bin) | Thin front ends: the iced 0.14 GUI (`gui/`), `rwpm run` (`run.rs`), the MCP server (`mcp/`), the one-window-per-user socket (`instance.rs`), the OFFLINE guard dialog (`guard.rs`) and the restart trampoline (`restart.rs`). <!-- crates/rwpm/src/main.rs:8-14; crates/rwpm/Cargo.toml --> |
| `rwpm-steam` (bin) | A separate helper that asks the running Steam client to download, subscribe to or unsubscribe from Workshop mods. It is a separate program because Valve's library must sit beside any program that links it, and `rwpm` never links it. <!-- crates/rwpm-steam/src/main.rs:1-8 --> |
| `payload/Rwpm.Payload` (C#) | `Rwpm.Payload.dll`, net48, entry `Doorstop.Entrypoint.Start`, no game references. RimWorld 1.6. |
| `payload/Rwpm.Payload.Hook` (C#) | `Rwpm.Payload.Hook.dll`, net6.0, startup hook `StartupHook.Initialize`, no game references. RimWorld 1.7. |
| `payload/Shared` (C#) | `ModsRedirect.cs`, the mods-folder redirect that both payloads compile in. <!-- payload/Shared/ModsRedirect.cs:1-3; payload/Rwpm.Payload.Hook/Rwpm.Payload.Hook.csproj:17 --> |
| `vendor/unitydoorstop/4.5.0` | Upstream UnityDoorstop binaries (`libdoorstop.so`, `winhttp.dll`), checksummed, with the LGPL-2.1 licence. <!-- vendor/unitydoorstop/4.5.0/SHA256SUMS; scripts/package.sh:80-84 --> |

Main `rwpm-core` modules:

| Module | Job |
|---|---|
| `launch` | Builds the launch plan. Pure. |
| `profile` | Store, `profile.toml`, ids, OFFLINE freeze (`offline`), guard, health, mod list, `last-run.toml`, running-game detection, Profiles folder Move (`relocate`), Copy settings. |
| `mods` | Reads `ModsConfig.xml` and indexes installed mods by packageId. |
| `discovery` | Finds Steam, the game and the workshop folder (read only). |
| `winhttp` | Windows loader: inspect, install, remove, foreign-dll detection. |
| `consent` | Records consent for writes outside the tool's folders. |
| `rimsort` | RimSort instance export and launch lines. |
| `flatpak`, `appimage`, `paths` | Layout and launcher-copy logic. |
| `backup`, `modpack` | The `.rimrim` and `.rimpack` files. See [[Backup files]] and [[Modpack files]]. |
| `fetch`, `steamcmd` | Get the missing mods of a modpack: through the `rwpm-steam` helper, or with Valve's steamcmd. |
| `http` | The one small GET helper that every download shares: a size cap, a timeout, and HTTPS only. |
| `update_check`, `self_update`, `install_kind` | Look for a newer release, and download, check and install it. See [[Packaging and platforms]]. |

<!-- crates/rwpm-core/src/lib.rs:5-27 -->

## Where data lives

| What | Linux | Windows |
|---|---|---|
| App data (`<app data>`) | `~/.local/share/RimWorld Profile Manager` | `%LOCALAPPDATA%\RimWorld Profile Manager` |
| Profiles root (default) | `<app data>/profiles` | `<app data>\profiles` |
| Default profile (game's own dir) | `~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios` | `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios` |


With Flatpak Steam, the Linux paths move under `~/.var/app/com.valvesoftware.Steam` (`data/…` and `config/unity3d/…`). See [[Packaging and platforms]]. <!-- crates/rwpm-core/src/paths.rs:58-64 -->

Files in `<app data>`:

| File | Purpose |
|---|---|
| `settings.toml` | `schema`, `profiles_root`, `game_dir`, `steam_dir`, `setup_done`. |
| `run.lock` | Held by `rwpm run` while its game runs; also taken by Profiles folder Move. <!-- crates/rwpm-core/src/paths.rs:89-92; crates/rwpm-core/src/profile/relocate.rs:180-195 --> |
| `consent.toml` | Recorded consent (RimSort settings, Windows `winhttp.dll`). <!-- crates/rwpm-core/src/consent.rs:4, 10 --> |
| `installs.toml` | SHA-256 of each `winhttp.dll` rwpm installed. <!-- crates/rwpm-core/src/winhttp.rs:19, 66-78 --> |
| `backups/rimsort/settings-<time>.json` | Copy of RimSort's `settings.json` before each export. <!-- crates/rwpm/src/gui/update.rs:564; crates/rwpm-core/src/rimsort.rs:310-323 --> |
| `bin/` | Launcher copy (Flatpak Steam or AppImage only). |

Files in each profile folder `<profiles root>/<profile-id>/`:

| Path | Purpose |
|---|---|
| `profile.toml` | `schema = 1`, `name`, `mode`, `[[frozen_mods]]`. |
| `SaveData/` | The game's save-data root for this profile. |
| `Mods/` | Frozen mod copies (OFFLINE only). |
| `Player.log` | Unity log (1.6). |
| `Logs/Player.log`, `Logs/Player-prev.log` | Game log and the log of the game before (1.7). |
| `payload.log` | Payload log (OFFLINE on 1.6; LIVE and OFFLINE on 1.7). <!-- crates/rwpm-core/src/launch.rs:29, 245 --> |
| `last-run.toml` | Last launch attempt. |
| `rwpm.log` | Guard decisions and `rwpm run` problems. <!-- crates/rwpm/src/guard.rs:4-5, 20 --> |


## Things rwpm does not do

- It does not call the Steam Workshop web API. It fetches the missing mods of a modpack only when you ask, through the Steam client (the `rwpm-steam` helper) or with steamcmd. <!-- crates/rwpm-core/src/fetch.rs:1-7 -->
- It does not edit the load order or `activeMods`. RimSort or the in-game mod menu own that. The OFFLINE guard's "Turn off" is the one exception, and it only removes ids the player chose to drop.
- It does not ship Harmony.
- It does not yet finish the job on macOS. A macOS build exists, but double-click open and **Install update** are not ready there (see [[Packaging and platforms]]).
