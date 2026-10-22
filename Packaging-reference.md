# Packaging reference

Facts about the bundle, the Windows installer, the Flatpak layouts and the RimSort instance fields. For the reasons, see [[Packaging and platforms]]. For releases, see [[Release process]].

## The bundle

`scripts/package.sh linux|windows|macos` builds one bundle per OS. <!-- scripts/package.sh:1-4 -->

```
rwpm-<version>-<os>-x86_64/
├── rwpm  (rwpm.exe on Windows)
├── payload/Rwpm.Payload.dll       (RimWorld 1.6)
├── payload/Rwpm.Payload.Hook.dll  (RimWorld 1.7 startup hook)
├── doorstop/libdoorstop.so  (winhttp.dll on Windows)
├── LICENSE
├── licenses/
│   ├── UnityDoorstop-LGPL-2.1.txt
│   ├── font and icon licence texts
│   └── crates/  (third-party Rust crate licences)
├── icons/                    (Linux only)
├── install-desktop-entry.sh  (Linux only)
└── rwpm-mime.xml             (Linux only: the .rimrim file type)
```

<!-- scripts/package.sh:38-94, 128-131 -->

Output: `target/dist/rwpm-<version>-linux-x86_64.tar.gz` or `…-windows-x86_64.zip`. <!-- scripts/package.sh:4, 96-99 -->

`rwpm` finds the payloads and Doorstop beside its own executable: `<exe dir>/payload/Rwpm.Payload.dll`, `<exe dir>/payload/Rwpm.Payload.Hook.dll` and `<exe dir>/doorstop/`. <!-- crates/rwpm-core/src/launch.rs:68-73 --> <!-- crates/rwpm/src/run.rs:255-264; crates/rwpm-core/src/launch.rs:54-63 --> The folder layout is therefore part of the contract.

Build steps:

| Step | Detail |
|---|---|
| Rust binary, Linux | built inside Valve's Steam Runtime **soldier** SDK container, pinned by digest (see below) <!-- scripts/package.sh:9-11, 43-54 --> |
| Rust binary, Windows | cross-built with `x86_64-pc-windows-gnu` (mingw) <!-- scripts/package.sh:21-28, 72-75; rust-toolchain.toml --> |
| Payload | `dotnet build payload/Rwpm.Payload -c Release` <!-- scripts/package.sh:77-78 --> |
| 1.7 startup hook | `dotnet build payload/Rwpm.Payload.Hook -c Release`. Every bundle has it, because the launcher copy needs it. <!-- scripts/package.sh:128-131 --> |
| UnityDoorstop | copied from `vendor/unitydoorstop/4.5.0` after `sha256sum -c SHA256SUMS` <!-- scripts/package.sh:80-81 --> |
| Licences | rwpm MIT, UnityDoorstop LGPL-2.1, fonts, and every Rust crate's licence (`scripts/third_party.py`) <!-- scripts/package.sh:83-94 --> |

The workspace forbids `unsafe` Rust and denies all clippy lints. Release binaries are stripped. <!-- Cargo.toml:12-19 -->

## Windows installer

`scripts/installer.sh <unpacked windows bundle>` runs `makensis -WX` on `packaging/windows/rwpm.nsi`. Output: `target/dist/rwpm-<version>-windows-x86_64-setup.exe`. <!-- scripts/installer.sh:1-22 -->

| Property | Value |
|---|---|
| Scope | per user, no admin (`RequestExecutionLevel user`) <!-- packaging/windows/rwpm.nsi:8 --> |
| Default folder | `%LOCALAPPDATA%\Programs\RimWorld Profile Manager` (not the app data folder) <!-- packaging/windows/rwpm.nsi:22-23 --> |
| Upgrade | same folder, from `HKCU\…\Uninstall\rwpm` `InstallLocation` <!-- packaging/windows/rwpm.nsi:17, 24, 98 --> |
| In-use check | before changing any file, checks that `rwpm.exe`, `payload\Rwpm.Payload.dll` and `payload\Rwpm.Payload.Hook.dll` can be opened for writing; else Retry/Cancel; silent mode exits with code 2 <!-- packaging/windows/rwpm.nsi:48-79 --> |
| Old files on upgrade | `payload`, `doorstop`, `licenses` are emptied first, only if `rwpm.exe` is already there <!-- packaging/windows/rwpm.nsi:83-88 --> |
| Uninstall | removes only what it installed; never touches app data or the game folder <!-- packaging/windows/rwpm.nsi:3-4, 105-118 --> |
| File type | per user: `HKCU\Software\Classes\.rimrim` → `rwpm.backup`, with an icon and the open command `"rwpm.exe" "%1"`. Uninstall removes `.rimrim` only if it still names `rwpm.backup`. See [[Backup files]]. <!-- packaging/windows/rwpm.nsi --> |

The payload dll is in the in-use check because the game holds it open while an OFFLINE profile runs. <!-- packaging/windows/rwpm.nsi:48-49 -->

The uninstall confirm page tells the player to run "Remove from game folder" in the app first, and to clear RimWorld's launch options in Steam. Otherwise Steam cannot start the game. <!-- packaging/windows/rwpm.nsi:38 -->

VM test 2026-10-12: install, upgrade, custom folder, in-use refuse and uninstall (32 checks) passed; an e2e Restart from an app path with spaces passed.

## Flatpak layout choice

rwpm picks one layout per process: <!-- crates/rwpm-core/src/paths.rs:11-56 -->

| Situation | Layout |
|---|---|
| inside a Flatpak sandbox (`/.flatpak-info` exists), or Windows | Standard |
| RimWorld only in Flatpak Steam | FlatpakSteam |
| RimWorld in both, and `~/.var/app/com.valvesoftware.Steam/data/RimWorld Profile Manager` exists | FlatpakSteam |
| otherwise | Standard |

<!-- crates/rwpm-core/src/flatpak.rs:24-27; crates/rwpm-core/src/paths.rs:28-40 -->

In the FlatpakSteam layout, app data and the Default save dir are under `~/.var/app/com.valvesoftware.Steam/{data,config}`. These are the same absolute paths that the sandbox sees as its standard XDG folders. So the host GUI and an in-sandbox `rwpm run` see the same profiles. <!-- crates/rwpm-core/src/paths.rs:58-106 -->

Profiles in the other layout's folder are not migrated. The app ignores them and shows a lasting notice with a button to open that folder. <!-- crates/rwpm-core/src/paths.rs:108-121 -->

## RimSort instance fields

RimSort keeps instances in `<data-local>/RimSort/settings.json`. <!-- crates/rwpm-core/src/rimsort.rs:16-23 --> RimSort converts each instance with `msgspec.convert(dict, Instance)`. A field with the wrong type breaks every instance, so rwpm writes all 13 fields with RimSort's own types. <!-- crates/rwpm-core/src/rimsort.rs:3-6, 172-208 -->

| Field | Value written |
|---|---|
| `name` | profile name, or `<name> (rwpm)`, `<name> (rwpm) 2`, … if taken |
| `game_folder` | game install |
| `config_folder` | `<profile>/SaveData/Config` |
| `local_folder` | `<profile>/Mods` (OFFLINE) or `<install>/Mods` (LIVE) |
| `workshop_folder` | workshop content dir; empty for a non-Steam install |
| `run_args` | `'<rwpm>' run --from rimsort <profile-id> -- %command%` (string) |
| `steam_client_integration` | `true` for a Steam install, else `false` |
| `launch_via_steam_protocol` | `false` (RimSort ignores `run_args` with it on) |
| `steamcmd_auto_clear_depot_cache`, `steamcmd_install_path`, `steamcmd_ignore`, `instance_folder_override`, `initial_setup` | RimSort's defaults for a new instance; kept as they are on update |

<!-- crates/rwpm-core/src/rimsort.rs:171-228, 264-272 -->

`steam_client_integration = true` stops RimSort deleting `steam_appid.txt` on each launch. rwpm also sets `SteamAppId` itself.

On Windows the path is quoted with `"` and on Linux with `'`, for RimSort's POSIX shlex parser. A path containing `=` or the quote character is refused, because RimSort would read a token with `=` before `%command%` as an env var. <!-- crates/rwpm-core/src/rimsort.rs:211-217, 255-262 -->
