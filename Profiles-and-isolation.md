# Profiles and isolation

This page explains what separates one profile from another, how OFFLINE freezing works, and the checks around a launch. For how to create and manage profiles in the app, see [[Profiles]] and [[Health and mod list]]. For the big picture, see [[How it works]].

## What a profile isolates

Each profile has its own saves, settings, log and (OFFLINE only) mods folder. The tables of what is isolated and what is shared are in [[Profile files reference]].

## `-savedatafolder`

The game reads `savedatafolder` from its command line. The match is case-insensitive, with or without a leading `-`, and the argument is split on `=`.

Because of the split on `=`, rwpm has rules for the path:

- The path must not contain `=`. The profiles root is refused if it does, and profile ids never contain `=`. <!-- crates/rwpm-core/src/profile/store.rs:119-129 -->
- The path must not end in `/` or `\`. The game's `TrimEnd` result is discarded (GenFilePaths.cs:101), so rwpm strips a trailing separator itself.
- The argument is one argv token: `-savedatafolder=<path>`, never two. <!-- crates/rwpm-core/src/launch.rs:410-429 -->

If `%command%` already holds a `-savedatafolder=` or `-logFile <x>` (any case), rwpm removes it and prints what it replaced. The game takes the first match, so a stale one would win. <!-- crates/rwpm-core/src/launch.rs:176-194; crates/rwpm/src/run.rs:153-158 -->

## The Default profile

Default is built in. It is the game's own save-data folder.

- It is launched without `-savedatafolder` and without `-logFile`. Steam Cloud keeps syncing it, and Unity writes the log to `<game save dir>/Player.log`. On 1.7 it gets no startup hook, and the game writes the log to `<game save dir>/Logs/Player.log`.
- It has no folder and no `profile.toml`.
- It is always LIVE. It cannot be renamed, moved or deleted.
- It can be cloned. A clone of Default leaves out `Player.log`, `Player-prev.log` and `steam_autocloud.vdf`. The clone is not cloud-synced. <!-- crates/rwpm-core/src/profile/store.rs:16-18, 234-238 -->
- Its `last-run.toml` lives in `<profiles root>/default/`. The profile list skips that folder. <!-- crates/rwpm-core/src/profile/last_run.rs:1-3, 68-74 -->

## `profile.toml`

Each profile folder has a `profile.toml`. Its fields are in [[Profile files reference]]. A new profile gets its folder by an atomic `create_dir` on a free id, and `profile.toml` is written last, so a half-made profile is never listed.

## LIVE and OFFLINE

| | LIVE | OFFLINE |
|---|---|---|
| Mods the game sees | `<install>/Data`, `<install>/Mods`, workshop | `<install>/Data`, `<profile>/Mods`, workshop |
| Doorstop / payload (1.6) | none | yes |
| Startup hook (1.7) | log redirect only | mods redirect and log redirect |
| Affected by workshop updates | yes | no, for frozen mods |

In OFFLINE the game does not see `<install>/Mods`. Subscribed workshop items are still listed. A workshop item turned on in the game therefore loads live from the workshop. The guard reports this before launch. <!-- crates/rwpm-core/src/profile/guard.rs:3-5 -->

### Going OFFLINE (freezing)

Going OFFLINE copies only the mods in the profile's `activeMods` (from `SaveData/Config/ModsConfig.xml`). Each one is found by packageId in `<install>/Mods` and the workshop folder.

It runs in two phases. <!-- crates/rwpm-core/src/profile/offline.rs:1-3 -->

1. **Plan (read only).** `plan_offline` lists the copies, their size, the free space, conflicts to ask about, missing mods, and mods kept from an earlier freeze. <!-- crates/rwpm-core/src/profile/offline.rs:41-106 -->
2. **Apply.** `apply_offline` copies into a staging folder and swaps it in. <!-- crates/rwpm-core/src/profile/offline.rs:163-236 -->

Rules the plan follows:

- Official content (`Data`) is never copied. <!-- crates/rwpm-core/src/profile/offline.rs:126-128 -->
- An active `<id>_steam` resolves to the workshop source. When a local mod and a workshop item share a packageId, the game gives the workshop one the `_steam` suffix.
- If two sources for one packageId are both candidates, the player picks one. Both are never copied.
- A profile with no `ModsConfig.xml` yet has nothing to freeze. It still becomes OFFLINE. The guard catches mods turned on later.
- If frozen copies already exist and this is not a Refresh, only the mode flips. <!-- crates/rwpm-core/src/profile/offline.rs:75-78, 206-210 -->
- On Refresh, an active mod whose source is gone keeps its old frozen copy. <!-- crates/rwpm-core/src/profile/offline.rs:50-51, 119-123 -->

How the copy is made:

- **Real folders only.** No symlinks, no junctions, no shared store.
- **Reflink where possible.** Files are copied with `reflink_copy::reflink_or_copy`. On btrfs, XFS, APFS and ReFS the data blocks are shared until changed; elsewhere it is a plain copy. Symlinks inside a mod are recreated, never followed. <!-- crates/rwpm-core/src/fs_copy.rs:1-8, 39-45 -->
- **Torn-copy check.** rwpm takes a fingerprint of the source (file count, bytes, newest mtime) before and after each copy. If Steam changed the source meanwhile, it copies once more, then gives up with an error. <!-- crates/rwpm-core/src/profile/offline.rs:334-374 -->
- **Staging and swap.** The new set is built in `Mods.rwpm-new`. Then the old `Mods` becomes `Mods.rwpm-old`, staging becomes `Mods`, and `profile.toml` is written. Each step is undone on failure. The old copies go to the recycle bin. <!-- crates/rwpm-core/src/profile/offline.rs:20-21, 376-418 -->
- **Hand-added folders are kept.** Folders in `Mods/` that no frozen record covers are carried over. <!-- crates/rwpm-core/src/profile/offline.rs:261-275, 324-329 -->
- **Refused while any RimWorld runs.** <!-- crates/rwpm-core/src/profile/offline.rs:200-202 -->

Going LIVE only flips `mode`. The frozen copies stay, so going OFFLINE again restores them. <!-- crates/rwpm-core/src/profile/offline.rs:420-438 -->

### Why folder names are kept

The copy's folder name is the source folder name. For a workshop mod that is the workshop id.

RimWorld names a mod's settings file `Mod_<identifier>_<handle>.xml` in `Config/`, and the identifier is the mod's folder name (LoadedModManager.cs:517). If the folder were renamed, the mod would look for a different settings file and the player's settings would seem lost. RimSort has this problem when it renames folders (RimSort #1849).

Since names never change, two mods cannot share one folder name. rwpm refuses the freeze if they would (case-insensitive check). <!-- crates/rwpm-core/src/profile/offline.rs:277-292 -->

## The pre-launch guard

An OFFLINE launch should load every active mod from `<profile>/Mods`. Before the game starts, `rwpm run` checks this.

`check_offline` builds the mod list the OFFLINE game will see (`Data`, the profile's `Mods`, the workshop). It checks each active packageId. <!-- crates/rwpm-core/src/profile/guard.rs:55-108 --> The result for each kind of mod is in [[Profile files reference]].

If anything is unfrozen, a small native dialog asks the player what to do. The four buttons are in [[Profile files reference]].

The dialog is `zenity` on Linux and a Windows PowerShell WinForms window on Windows. If no dialog can be shown, the game launches and the reason goes to `<profile>/rwpm.log`. Play is never blocked silently. <!-- crates/rwpm/src/guard.rs:4-5, 64-73 --> If a fix fails, the error is shown and the launch is cancelled. <!-- crates/rwpm/src/guard.rs:91-101 -->

`RWPM_GUARD_CHOICE` answers the dialog without showing it. See [[Profile files reference]].

## One game at a time: `run.lock`

Profiles share `temporaryCachePath`, and the game wipes it on exit. So only one RimWorld may run.

- `rwpm run` holds an exclusive OS file lock on `<app data>/run.lock` from before the "is a game running?" check until the last game process exits. The OS releases it if rwpm dies. <!-- crates/rwpm/src/run.rs:3-4, 216-238 -->
- "Running" means a live game process, not the `rwpm run` child PID. Any process named `RimWorldLinux`, `RimWorldWin64.exe`, `RimWorld` or `RimWorld.exe` counts, whoever started it. The last two are the 1.7 programs.
- For one profile, "running" means a process whose command line holds that profile's exact `-savedatafolder=` token. This also catches the in-game Restart child. <!-- crates/rwpm-core/src/profile/running.rs:1-30 -->
- Profiles folder Move takes the same lock. <!-- crates/rwpm-core/src/profile/relocate.rs:180-195 -->
- Delete refuses a running profile. Clone, freeze, guard fixes and Copy settings refuse while any RimWorld runs. <!-- crates/rwpm-core/src/profile/store.rs:285-293, 224-226; crates/rwpm-core/src/profile/offline.rs:200-202 -->

## `last-run.toml`

`rwpm run` writes `<profile>/last-run.toml` for every launch attempt, when the game starts and again at exit. The fields are in [[Profile files reference]]. The GUI reads it to show "played … ago", who started the last run, and how it ended.

## Copy settings

Copy settings copies parts of one profile's save data into another. Groups:

The groups and their defaults are in [[Profile files reference]].

It never copies `Saves/` and never writes into Default. A target file or folder with the same name goes to the recycle bin before it is replaced; files only in the target are kept. It is refused while any RimWorld runs.

## Profiles folder Move

Move copies every profile to the new root, compares the copy byte for byte, switches `settings.toml`, and only then sends the old folders to the recycle bin. A `.rwpm-move` marker in the target lets an interrupted move be retried. <!-- crates/rwpm-core/src/profile/relocate.rs:1-3, 20 --> RimSort instances that still point at the old root are listed so they can be added again.
