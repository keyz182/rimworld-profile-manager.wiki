# RimWorld startup

This page covers the parts of RimWorld's startup that rwpm relies on. Game-code references (`File.cs:line`) are to the decompiled RimWorld 1.6 source, as recorded in the project's research notes (SPEC.md §R). They can move between game versions.

Sections 1 to 8 describe RimWorld 1.6 (Unity). RimWorld 1.7 runs on a different engine. See [9. RimWorld 1.7 (Waylith)](#9-rimworld-17-waylith). <!-- SPEC.md:112 -->

See [[Doorstop and the payload]] for rwpm's side of each step.

## Sequence

```mermaid
flowchart TD
    A[Process start: RimWorldLinux / RimWorldWin64.exe] --> B[Unity player starts]
    B --> C[Mono runtime / JIT init]
    C -->|OFFLINE only| D[UnityDoorstop runs Rwpm.Payload: Doorstop.Entrypoint.Start]
    D --> E[Payload sets GenFilePaths.modsFolderPath]
    C -->|LIVE| F
    E --> F[Assembly-CSharp loads; Root starts]
    F --> G[SteamManager: RestartAppIfNecessary, SteamAPI.Init]
    F --> H[ModLister static ctor: scan Data, Mods, workshop]
    H --> I[ModsConfig.xml activeMods from SaveData/Config]
    I --> J[Mods load; mod settings from Config/Mod_folder_class.xml]
    J --> K[Main menu]
    K -->|mod list changed| L[GenCommandLine.Restart: start argv0 with same args, then shut down]
    L --> A
```

The exact order of the Steam step and the mod scan is not recorded in the spec. The diagram shows only that both happen after the payload has run.

## 1. Unity player and Mono init

The game is a Unity player. Mono initialises its JIT before any game assembly loads. UnityDoorstop hooks this point and runs its target assembly there: before `Root.cs:102` and before the `ModLister` static constructor (ModLister.cs:77). <!-- SPEC.md:63 -->

That timing is what makes a one-field write enough. Nothing has read the mods path yet.

## 2. Where the mods folder comes from

`Verse.GenFilePaths` holds the path in a private static field: <!-- SPEC.md:14; SPEC.md:61 -->

```csharp
private static string modsFolderPath = null;   // GenFilePaths.cs:13
```

The `ModsFolderPath` getter (GenFilePaths.cs:155-165) fills the field on first use with `GetOrCreateModsFolder("Mods")`. That is the parent of `UnityData.dataPath` plus `Mods`, and the folder is created if missing (GenFilePaths.cs:416-427). There is no launch flag for it. <!-- SPEC.md:61 -->

Consequences for rwpm:

- If the field is already set, the getter returns it unchanged. The payload sets it first. <!-- payload/Rwpm.Payload/Entrypoint.cs:191-196 -->
- A preset value also skips `GetOrCreateModsFolder`, so the folder is not created. `ModLister`'s scan throws on a missing folder (ModLister.cs:111). The payload creates `<profile>/Mods` itself. <!-- SPEC.md:99 -->

## 3. Save data: `-savedatafolder`

`GenFilePaths.SaveDataFolderPath` checks the command line for `savedatafolder` (GenFilePaths.cs:99). It overrides all saves and `Config/`. <!-- SPEC.md:60 -->

`GenCommandLine.TryGetCommandLineArg` (GenCommandLine.cs:22-40): <!-- SPEC.md:60 -->

- looks only at args that contain `=`;
- splits on `=` and needs exactly two parts;
- compares the key to `savedatafolder` or `-savedatafolder`, ignoring case;
- takes the first match.

So a path with `=` in it fails, and an earlier stale `-savedatafolder=` wins over a later one. rwpm keeps `=` out of profile paths and strips incoming copies of the flag. <!-- SPEC.md:87; crates/rwpm-core/src/launch.rs:176-194 -->

The setter path is not trimmed: `GenFilePaths.cs:101` calls `TrimEnd` but discards the result. rwpm never passes a trailing separator. <!-- SPEC.md:87 -->

Without the flag, save data goes to Unity's `persistentDataPath` on Windows and Linux (GenFilePaths.cs:110-129). On macOS it goes to `~/Library/Application Support/RimWorld`. <!-- SPEC.md:74 -->

## 4. Mod discovery and `activeMods`

`ModLister` builds the installed list in this order (ModLister.cs:100-130, 290-330): <!-- SPEC.md:59 -->

1. official content in `<install>/Data`;
2. `<install>/Mods` (or, under the payload, `<profile>/Mods`);
3. workshop items (SteamUGC).

If a local mod and a workshop item share a packageId, the workshop one gets a `_steam` suffix; the local one keeps the plain id. <!-- SPEC.md:59 --> rwpm's mod index follows the same rules. <!-- crates/rwpm-core/src/mods/mod.rs:1-13 -->

The active mods and their load order are in `<save data>/Config/ModsConfig.xml`, under `activeMods`, as lowercased packageIds. <!-- crates/rwpm-core/src/mods/config.rs:1-7 --> Because `Config/` follows `-savedatafolder`, each profile has its own mod list.

When two active sources share a packageId, the game's behaviour is in ModLister.cs:314-319 and ModsConfig.cs:132-135. rwpm asks the player which one to freeze rather than copy both. <!-- SPEC.md:103 -->

## 5. Mod settings files

Mod settings are stored as `Config/Mod_<identifier>_<handle>.xml`. The identifier is the mod's folder name (LoadedModManager.cs:517). <!-- SPEC.md:70 -->

This is why frozen copies keep the source folder name. See [[Profiles and isolation]].

## 6. Steam: `RestartAppIfNecessary`, `SteamAppId`, `steam_appid.txt`

At start, the game's Steam manager calls `SteamAPI.RestartAppIfNecessary`. If it returns true, the game quits so Steam can start it again. Then it calls `SteamAPI.Init()`. <!-- game Source/Verse/Steam/SteamManager.cs:34 (RestartAppIfNecessary), :45-49 (Init); read from decompiled 1.6 source, not in SPEC.md -->(SteamManager.cs:34)

For a launch that does not come from Steam, two things matter:

- If `<install>/steam_appid.txt` is present, `RestartAppIfNecessary` returns false (R10, verified for 294100 on Linux and Windows installs 2026-10-11). <!-- SPEC.md:68 -->
- That file is not guaranteed. RimSort deletes it on each launch when its `steam_client_integration` is false (the default) (R17). <!-- SPEC.md:75 -->

So `rwpm run` sets `SteamAppId=294100` in the child env, in every mode, on every OS. <!-- SPEC.md:107; crates/rwpm-core/src/launch.rs:116-117 --> Both spikes showed Steam init succeeds this way without `steam_appid.txt`, and the workshop is listed. <!-- SPEC.md:78-79; SPEC.md:127 -->

An earlier version of the spec planned a warning for a LIVE launch not started by Steam, with no `steam_appid.txt`, in case the environment variable was not enough (V22, WorkshopItems.cs:64). The spikes proved it is enough, so the spec retires that rule and the code has no such warning. <!-- SPEC.md:105; SPEC.md:22 -->

With Flatpak Steam, a game started from the host cannot reach Steam. So the app's Play runs `rwpm` inside Steam's sandbox. A RimSort-started game on the host has `SteamAPI.Init` fail (LIVE workshop mods lost); this is a known limitation. <!-- SPEC.md:114 -->

## 7. The in-game Restart

This section describes 1.6. The 1.7 Restart is different; see section 9. <!-- SPEC.md:115 -->

When the player changes the mod list in the game, `ModsConfig.RestartFromChangedMods` shows a dialog. Its button calls `GenCommandLine.Restart`. <!-- SPEC.md:69 (ModsConfig.cs:509) -->

`GenCommandLine.Restart` (GenCommandLine.cs:41-66): <!-- SPEC.md:69 -->

1. takes `Environment.GetCommandLineArgs()`;
2. uses element 0 as the program and quotes the rest as its arguments;
3. starts that process, which inherits the environment;
4. then shuts the current game down.

What this means for rwpm:

| Fact | Consequence |
|---|---|
| The child gets the same args. | It keeps `-savedatafolder` and `-logFile`. On Windows it also keeps `--doorstop-*`. <!-- SPEC.md:69 --> |
| The child inherits the env. | It inherits Doorstop's `DOORSTOP_INITIALIZED` / `DOORSTOP_DISABLE` guards unless the payload cleared them. <!-- SPEC.md:15; SPEC.md:84 --> |
| The program is argv[0]. | On Linux rwpm sets argv[0] to itself, so the Restart goes through rwpm, which re-adds Doorstop. See [[Doorstop and the payload]]. <!-- SPEC.md:111 --> |
| The child starts before the parent quits. | There is no gap with zero game processes. `rwpm run` waits for its child, then polls until no RimWorld process is left. It keeps `run.lock` for the whole time. <!-- SPEC.md:100; crates/rwpm/src/run.rs:166-170 --> |

`rwpm run`'s exit code is that of the process it spawned, not of the restarted game. <!-- crates/rwpm/src/run.rs:166-171 -->

The AppImage case was tested live: the AppImage closed and its mount was gone before the in-game Restart, and the redirect held for both loads, because launch lines name the launcher copy and not the mount. <!-- SPEC.md:160 -->

## 8. Shutdown: shared temporary cache

On exit, the game wipes Unity's `temporaryCachePath` (Root.cs:196-212; GenFilePaths.cs:215). All profiles share it. That is why rwpm allows only one game at a time. <!-- SPEC.md:27; SPEC.md:71 -->

## 9. RimWorld 1.7 (Waylith)

RimWorld 1.7 (Steam's `unstable` branch) runs on Waylith: CoreCLR `net10.0` with Vulkan, and no Unity player or Mono. <!-- SPEC.md:112 -->

### The install

| | Linux | Windows |
|---|---|---|
| Game program | `<install>/RimWorld` (no `RimWorldLinux`, no `start_RimWorld.sh`) | `<install>\RimWorld.exe` (no `RimWorldWin64.exe`) |
| Engine marker | `Waylith.dll` beside the program | `Waylith.dll` beside the program |

<!-- SPEC.md:112; SPEC.md:119; SPEC.md:192; crates/rwpm-core/src/discovery.rs:19-26 -->

rwpm treats an install with `Waylith.dll` as 1.7. Discovery accepts it, `rwpm run` finds that program behind any wrappers in `%command%`, and the running-game check counts `RimWorld` and `RimWorld.exe`. <!-- SPEC.md:192; crates/rwpm-core/src/discovery.rs:35-42, 187-193; crates/rwpm-core/src/launch.rs:180-190; crates/rwpm-core/src/profile/running.rs:36-44 -->

macOS 1.7 is not supported yet. <!-- SPEC.md:54; crates/rwpm-core/src/discovery.rs:21-22 -->

### Startup

```mermaid
flowchart TD
    A[Process start: RimWorld / RimWorld.exe] --> B[CoreCLR starts]
    B -->|stored profile| C[Startup hook: Rwpm.Payload.Hook]
    C -->|OFFLINE| D[Set GenFilePaths.modsFolderPath]
    C --> E[FileLog.SetDirectory: profile]
    B -->|Default| F
    D --> F[Game Main]
    E --> F
    F --> G[ModLister scan; ModsConfig.xml from SaveData/Config]
    G --> H[Main menu]
```

<!-- SPEC.md:114; SPEC.md:187; SPEC.md:190 -->

- **File paths are the same as on 1.6.** `-savedatafolder` is read through `GenCommandLine.TryGetCommandLineArg`. `modsFolderPath` is the same private static field, the parent of `UnityData.dataPath` plus `Mods`. So the same reflection write works. <!-- SPEC.md:113 -->
- **The hook runs before `Main`.** The spike saw the `modsFolderPath` patch about 60 ms after start, before `ModLister`. <!-- SPEC.md:114 -->
- **The 1.6 mod list does not carry over.** When 1.7 reads an older `ModsConfig.xml`, it resets it and the active list is empty. <!-- SPEC.md:112 --> See [[RimWorld 1.7]].

### The log

Waylith ignores `-logFile`. `Waylith.Logging.FileLog` writes `<dir>/Logs/Player.log` and moves the old one to `Player-prev.log`. Its first `SetDirectory` call wins. Without the hook, the folder is Default's save folder, even with `-savedatafolder`. There is no command-line or env override. <!-- SPEC.md:116 -->

| Profile | Log |
|---|---|
| Stored profile (LIVE or OFFLINE) | `<profile>/Logs/Player.log` (the hook calls `SetDirectory` before `Main`) |
| Default | `<default save dir>/Logs/Player.log` |

<!-- SPEC.md:190; crates/rwpm-core/src/profile/store.rs:87-96 -->

The game also writes each message to stdout, with ANSI colours and a time but no date. rwpm does not save that output. <!-- SPEC.md:117; SPEC.md:57 -->

### Steam

`rwpm run` still sets `SteamAppId=294100` on 1.7. <!-- crates/rwpm-core/src/launch.rs:208 --> On Windows, the 1.7 `%command%` is one quoted `"<install>\RimWorld.exe"`, and Steam sets `SteamAppId` and `SteamGameId` to 294100. <!-- SPEC.md:120 -->

### The in-game Restart

`GenCommandLine.Restart` calls `Waylith.RestartManager`. After shutdown, it starts `Environment.ProcessPath` with the same args plus `-WaitForExitingPid=<old pid>`. The new process inherits the env. It calls `setsid`, so it is detached from its parent. The first process then exits with code 0 while the game runs on. <!-- SPEC.md:115 -->

What this means for rwpm:

| Fact | Consequence |
|---|---|
| The new process inherits the env. | It gets `DOTNET_STARTUP_HOOKS` again, so the hook runs again and the redirect holds. <!-- SPEC.md:189; SPEC.md:120 --> |
| The program is the game, not argv[0]. | rwpm needs no restart trampoline on 1.7. <!-- SPEC.md:52 --> |
| The first process exits before the game ends. | `rwpm run` polls until no game process is left, so it keeps `run.lock` until the replacement exits. <!-- SPEC.md:191; crates/rwpm/src/run.rs:170-174 --> |
