# Doorstop and the payload

OFFLINE profiles need the game to read mods from `<profile>/Mods` instead of `<install>/Mods`. RimWorld has no launch flag for this: the path is hard-coded as the parent of `UnityData.dataPath` plus `/Mods`, and cached in a private static field (R3). <!-- SPEC.md:61 -->

On RimWorld 1.6 (Unity), rwpm solves this with two parts:

1. **UnityDoorstop 4.5.0**, unmodified upstream. It runs a .NET assembly at Mono init, before the game's code. <!-- SPEC.md:14; SPEC.md:63 -->
2. **`Rwpm.Payload.dll`**, a small C# assembly. It sets the cached field to the profile's Mods folder. <!-- payload/Rwpm.Payload/Entrypoint.cs:8-12 -->

LIVE profiles use neither. A LIVE launch has no `DOORSTOP_*` env, no `LD_PRELOAD` change, and no `--doorstop-*` args. <!-- SPEC.md:96; crates/rwpm-core/src/launch.rs:378-407 -->

RimWorld 1.7 (Waylith) has no Unity and no Mono, so Doorstop cannot load there. rwpm uses a .NET startup hook instead. See [RimWorld 1.7: startup hook](#rimworld-17-startup-hook). <!-- SPEC.md:51; SPEC.md:112 -->

See [[How it works]] for the overall flow and [[RimWorld startup]] for the game side.

## The payload

Source: `payload/Rwpm.Payload/Entrypoint.cs`. Target framework `net48`; assembly name `Rwpm.Payload`; namespace `Doorstop`; no references to game assemblies. <!-- payload/Rwpm.Payload/Rwpm.Payload.csproj:3-7, 20-22; SPEC.md:53 -->

Doorstop calls `Doorstop.Entrypoint.Start()`. It runs at Mono JIT init, before `Root.cs:102` and before the `ModLister` static constructor (ModLister.cs:77). <!-- SPEC.md:63; SPEC.md:53 -->

### Inputs

| Env var | Meaning |
|---|---|
| `RWPM_MODS_DIR` | The profile's `Mods` folder. Absent: the payload does nothing. <!-- payload/Rwpm.Payload/Entrypoint.cs:15, 38-42 --> |
| `RWPM_PAYLOAD_LOG` | Optional log file. rwpm sets it to `<profile>/payload.log`. <!-- payload/Rwpm.Payload/Entrypoint.cs:16; crates/rwpm-core/src/launch.rs:209 --> |
| `RWPM_RESTART` | Set by rwpm on Linux OFFLINE launches. Tells the payload the restart trampoline is in place. <!-- payload/Rwpm.Payload/Entrypoint.cs:20, 113-119 --> |
| `RWPM_CHAIN_TARGET` | Windows: a foreign Doorstop's own target assembly, to start after the redirect. <!-- payload/Rwpm.Payload/Entrypoint.cs:21; crates/rwpm-core/src/launch.rs:15-16 --> |

### What `Start()` does

In order: <!-- payload/Rwpm.Payload/Entrypoint.cs:29-60 -->

1. Read `RWPM_PAYLOAD_LOG` and `RWPM_MODS_DIR`. Log the pid and argv. Return if `RWPM_MODS_DIR` is empty.
2. **Clear the Doorstop guards.** Unset `DOORSTOP_INITIALIZED` and `DOORSTOP_DISABLE` in this process. <!-- payload/Rwpm.Payload/Entrypoint.cs:92-105 -->
3. **Create `<profile>/Mods` if it is missing.** The game normally creates the folder in `GetOrCreateModsFolder`. A preset path skips that, and the `ModLister` scan throws on a missing folder. <!-- payload/Rwpm.Payload/Entrypoint.cs:143-158; SPEC.md:99 -->
4. **Hook `AppDomain.AssemblyLoad`**, then patch every assembly already loaded. <!-- payload/Rwpm.Payload/Entrypoint.cs:47-51 -->
5. **Linux only:** turn Doorstop off for processes the game starts. <!-- payload/Rwpm.Payload/Entrypoint.cs:52, 107-138 -->
6. **Chain-load** a foreign Doorstop target, if one is given. <!-- payload/Rwpm.Payload/Entrypoint.cs:58-59, 62-90 -->

### The reflection write

For each loaded, non-dynamic assembly that has a type `Verse.GenFilePaths`: <!-- payload/Rwpm.Payload/Entrypoint.cs:172-201 -->

```csharp
FieldInfo field = type.GetField("modsFolderPath", BindingFlags.Static | BindingFlags.NonPublic);
if (field == null || field.FieldType != typeof(string))
    throw new MissingFieldException("Verse.GenFilePaths", "modsFolderPath");
field.SetValue(null, modsDir);
```

The game's getter only fills the field when it is `null` (GenFilePaths.cs:155-165). <!-- SPEC.md:61 --> A preset value is used as is, so every later read of `ModsFolderPath` returns the profile's folder.

### Why no Harmony

Vanilla RimWorld does not ship `0Harmony`. A tool that ships its own copy forces that Harmony version on every mod (R7). <!-- SPEC.md:65 --> The payload needs one field write, so plain reflection is enough. rwpm does not ship `0Harmony`. <!-- SPEC.md:14 -->

### The second `Assembly-CSharp` (Prepatcher)

Prepatcher is an ordinary mod. It rewrites `Assembly-CSharp` in memory and loads the result as a new copy in the same process (R6). <!-- SPEC.md:64 --> That copy has its own `GenFilePaths` with a fresh `null` field.

The payload's `AssemblyLoad` hook sees the new assembly and patches it too. The path comes from the payload's own static field, never from the reloaded `GenFilePaths`. <!-- SPEC.md:85; payload/Rwpm.Payload/Entrypoint.cs:23, 160-170 --> The Linux spike saw Prepatcher load a second `Assembly-CSharp` in the same pid with the redirect intact. <!-- SPEC.md:78 -->

### Fail closed

Any exception while setting up or patching ends the process with `Environment.FailFast`, after a `FATAL` log line. The game must never start an OFFLINE profile with the install's Mods folder. <!-- payload/Rwpm.Payload/Entrypoint.cs:54-57, 166-169, 208-212; SPEC.md:109 -->

Observed exit codes: 134 on Linux, no window (R20); -1073740791 (`0xC0000409`) on Windows (R21). <!-- SPEC.md:78-79 -->

Logging itself never breaks the redirect: an `IOException` while writing the log is ignored. <!-- payload/Rwpm.Payload/Entrypoint.cs:214-228 -->

### Clearing the Doorstop guards

Doorstop protects against double injection with env vars:

- On every OS, the bootstrap skips if `DOORSTOP_INITIALIZED` is set.
- On Windows, Doorstop also sets `DOORSTOP_DISABLE=TRUE` after its hooks.
- `ignore_disabled_env` exists only in the ini file, not as a command-line option.

<!-- SPEC.md:76 -->

The in-game Restart starts a child that inherits the game's environment (R11). <!-- SPEC.md:69 --> Without help, the child would see these guards and skip Doorstop. The child would then load the install's Mods.

So the guards are cleared twice:

| Where | What |
|---|---|
| `rwpm run`, before spawning | removes `DOORSTOP_INITIALIZED` and `DOORSTOP_DISABLE` from the child env (a stale guard from a parent Doorstop process). <!-- crates/rwpm-core/src/launch.rs:207-208; SPEC.md:86 --> |
| payload, at start | unsets both in the game process, so the Restart child inherits a clean env. <!-- payload/Rwpm.Payload/Entrypoint.cs:102-103; SPEC.md:84 --> |

The Windows VM spike showed the payload clear is needed and sufficient there (R21). <!-- SPEC.md:79 -->

### Chain-loading a foreign Doorstop target

When rwpm reuses another tool's Doorstop on Windows, rwpm's launch arguments replace that tool's target assembly. So the payload starts it: `Assembly.LoadFrom(target)`, then `Doorstop.Entrypoint.Start()` in it. <!-- payload/Rwpm.Payload/Entrypoint.cs:62-90 -->

This runs after the fail-closed block. A failure only loses the other tool's features, so it is logged and the game carries on. <!-- payload/Rwpm.Payload/Entrypoint.cs:58-59, 86-89 -->

The payload's assembly name must not be `Doorstop`. It would collide with pardeike's `Doorstop.dll` on chain-load. A unit test checks this. <!-- SPEC.md:106; crates/rwpm-core/src/launch.rs:694-705 -->

## Linux injection

This section applies to RimWorld 1.6. RimWorld 1.7 has no `start_RimWorld.sh`, and rwpm sets no Doorstop env and no `LD_PRELOAD` for it. <!-- SPEC.md:112; SPEC.md:187 -->

Doorstop on Linux is `libdoorstop.so`, loaded with `LD_PRELOAD` and configured only by env. The game install is not touched. <!-- SPEC.md:15; SPEC.md:62 -->

### Env rwpm sets

| Variable | Value |
|---|---|
| `DOORSTOP_ENABLED` | `1` |
| `DOORSTOP_TARGET_ASSEMBLY` | `<rwpm dir>/payload/Rwpm.Payload.dll` |
| `LD_PRELOAD` | `libdoorstop.so`, prepended to any existing value |
| `LD_LIBRARY_PATH` | `<rwpm dir>/doorstop`, prepended to any existing value |
| `RWPM_MODS_DIR`, `RWPM_PAYLOAD_LOG` | see above |
| `RWPM_RESTART`, `RWPM_GAME_EXE` | profile id and game ELF (restart trampoline) |
| `SteamAppId` | `294100` |

<!-- crates/rwpm-core/src/launch.rs:196-268 -->

Details:

- **Preload by name.** `LD_PRELOAD` splits on spaces as well as `:`. A path with a space would break, so rwpm preloads `libdoorstop.so` by name and puts its folder on `LD_LIBRARY_PATH` (R20). A Doorstop folder whose path contains `:` is refused. <!-- SPEC.md:78; crates/rwpm-core/src/launch.rs:243-255 -->
- **Prepend, never replace.** Steam preloads its overlay `.so`. rwpm keeps it. A restart child that already has `libdoorstop.so` in the list does not get it twice. <!-- SPEC.md:101; crates/rwpm-core/src/launch.rs:278-295 -->

### Why rwpm skips `start_RimWorld.sh`

Doorstop 4.5.0's constructor hooks `dlsym`, `fclose` and `dup2` in any process that has `DOORSTOP_ENABLED`, with no check of the target. The `dup2` hook turns stdout/stderr redirects into no-ops. Shell `$(…)` and redirects then break (R19, R22). <!-- SPEC.md:77; SPEC.md:80 -->

`start_RimWorld.sh` uses `$(…)` to find its folder. Under preload, its `cd` gets an empty path and the game never starts (B1). <!-- SPEC.md:165 -->

So when the command is `start_RimWorld.sh`, rwpm does what the script does itself: it runs `<dir>/RimWorldLinux` directly, with the working directory set to the game folder, `LC_ALL=C`, and the same args. <!-- SPEC.md:108; crates/rwpm-core/src/launch.rs:256-266 --> LIVE launches keep the script. <!-- crates/rwpm-core/src/launch.rs:568-581 -->

### Game-started helpers (`xdg-open`)

The same hook breaks shell helpers that the game starts, such as `xdg-open` for "Open folder" and URLs (B2). <!-- SPEC.md:166 -->

So on Linux, when `RWPM_RESTART` is set, the payload unsets `DOORSTOP_ENABLED` after it has done its work. It calls both `Environment.SetEnvironmentVariable` and libc `unsetenv`, because child processes inherit the native environ. <!-- payload/Rwpm.Payload/Entrypoint.cs:107-141; SPEC.md:111 -->

This is safe only because of the restart trampoline below. Without it, the in-game Restart child would start with Doorstop off.

### The restart trampoline (Linux)

On a Linux OFFLINE launch, rwpm starts the game with **argv[0] = the rwpm binary**, plus `RWPM_RESTART=<profile-id>` and `RWPM_GAME_EXE=<game ELF>`. <!-- crates/rwpm-core/src/launch.rs:217-223; crates/rwpm/src/run.rs:266-272 -->

`GenCommandLine.Restart` re-runs argv[0] with the same args (R11). <!-- SPEC.md:69 --> Unity starts fine with a foreign argv[0], and `GetCommandLineArgs()[0]` is that value (R22). <!-- SPEC.md:80 --> So the in-game Restart runs `rwpm <game args…>`.

rwpm sees `RWPM_RESTART` and a first argument that is not a subcommand, and enters restart mode: <!-- crates/rwpm/src/restart.rs:1-26, 40-69 -->

1. Read the profile id from `RWPM_RESTART` and the game from `RWPM_GAME_EXE`.
2. Build the launch plan again (this re-adds the Doorstop env and replaces the stale `-savedatafolder` / `-logFile`).
3. `exec` the game in the same process.

There is no lock and no guard in restart mode. The original `rwpm run` still holds the lock and is waiting. <!-- crates/rwpm/src/restart.rs:9 --> If restart mode fails, the reason goes to `<profile>/rwpm.log`. <!-- crates/rwpm/src/restart.rs:28-38 -->

The trampoline is Linux-only. <!-- crates/rwpm/src/restart.rs:77-80 -->

### Wrappers before the start script (Steam Linux Runtime, Flatpak)

`%command%` can have programs before `start_RimWorld.sh`, for example the Steam Linux Runtime or `gamemoderun`. Flatpak Steam's `%command%` is: <!-- SPEC.md:81 -->

```
_v2-entry-point --verb waitforexitandrun -- scout-on-soldier-entry-point-v2 -- start_RimWorld.sh
```

These wrappers are `/bin/sh` scripts. With Doorstop env on the whole chain, `$(readlink -f "$0")` came back empty and the game never started (B3). <!-- SPEC.md:167 -->

So for a Linux OFFLINE command with wrappers, rwpm builds two launches: <!-- crates/rwpm-core/src/launch.rs:144-174; SPEC.md:112 -->

- **Outer** (`rwpm run`): runs the wrappers unchanged, but puts `<rwpm> --rwpm-inner <game args…>` where the start script was. The wrappers get only `SteamAppId`, `RWPM_RESTART` and `RWPM_GAME_EXE=<script>`: no Doorstop env. The outer rwpm keeps the lock, the guard and the wait.
- **Inner** (`rwpm --rwpm-inner …`, inside the wrappers): restart mode. It drops `--rwpm-inner`, adds the Doorstop env, replaces the script with the ELF, and `exec`s the game.

The inner launch is also built up front, so missing payload files fail before any wrapper runs. <!-- crates/rwpm-core/src/launch.rs:158-159 -->

`--rwpm-inner` without `RWPM_RESTART` is not accepted: `rwpm` reports an unknown command and does not open the GUI. <!-- crates/rwpm/src/main.rs:20-41; SPEC.md:112 -->

## Windows injection

This section applies to RimWorld 1.6. On 1.7, rwpm never needs `winhttp.dll`, never asks to install it, and the health check does not look for it. One rule, `launch::needs_game_folder_loader`, decides this for `rwpm run`, the app's Play consent and the health check. <!-- SPEC.md:193; crates/rwpm-core/src/launch.rs:164-168; crates/rwpm/src/run.rs:150; crates/rwpm/src/gui/update.rs:480; crates/rwpm-core/src/profile/health.rs:68 -->

Doorstop on Windows is a `winhttp.dll` proxy placed beside `RimWorldWin64.exe`. <!-- SPEC.md:62 -->

### Inert without arguments

Doorstop's `enabled` default is false. The dll does nothing unless the game is started with: <!-- SPEC.md:62; SPEC.md:79 -->

```
--doorstop-enabled true --doorstop-target-assembly <path to Rwpm.Payload.dll>
```

rwpm adds these only for OFFLINE launches. <!-- crates/rwpm-core/src/launch.rs:226-232 --> LIVE launches, and launches that do not go through rwpm, run the game as normal. The Windows spike confirmed the dll is inert without the args (R21). <!-- SPEC.md:79 -->

The in-game Restart re-uses the same args and env (R11), so its child also gets Doorstop's args. With the guards cleared by the payload, Doorstop runs again in the child. <!-- SPEC.md:69; SPEC.md:84 -->

### Consent and ownership

The dll is the only file rwpm writes into a Steam folder. <!-- SPEC.md:12; SPEC.md:89 -->

- **Consent.** The player agrees once, in plain words. The consent is recorded in `<app data>/consent.toml` for this exact path. `winhttp::install` needs that record. <!-- crates/rwpm-core/src/consent.rs:1-34; crates/rwpm-core/src/winhttp.rs:110-121; crates/rwpm/src/gui/update.rs:583-607 -->
- **Ownership by hash.** After install, rwpm records the dll's SHA-256 in `<app data>/installs.toml`. A dll is "ours" only when its hash matches. <!-- crates/rwpm-core/src/winhttp.rs:5-6, 80-108, 223-241 -->
- **Atomic write.** The dll is written to `.rwpm-winhttp.tmp` in the game folder, then renamed. <!-- crates/rwpm-core/src/winhttp.rs:125-129 -->
- **Remove.** "Remove from game folder" deletes the dll only if it is still ours. <!-- crates/rwpm-core/src/winhttp.rs:143-155 -->

`inspect` gives one of four states: <!-- crates/rwpm-core/src/winhttp.rs:25-34 -->

| State | Meaning | OFFLINE launch |
|---|---|---|
| `Absent` | no dll, none installed by rwpm | refused: "open RimWorld Profile Manager to set it up" |
| `Ours` | hash matches the record | allowed |
| `Missing` | rwpm installed one, it is gone (e.g. a game update) | refused; repairable from the app |
| `Foreign` | any other `winhttp.dll` | allowed only if compatible |

<!-- crates/rwpm-core/src/winhttp.rs:132-141; crates/rwpm/src/run.rs:240-253 -->

A refused launch is logged in `<profile>/rwpm.log` and recorded as `refused` in `last-run.toml`. <!-- crates/rwpm/src/run.rs:249-252, 115-121 -->

Steam's "verify integrity" left an extra `winhttp.dll` present and unchanged in the VM test. What a game *update* does to it is still unverified. <!-- SPEC.md:79 -->

### Foreign `winhttp.dll`

Another tool's `winhttp.dll` (for example pardeike's Rimworld-Doorstop) is never overwritten or removed. <!-- SPEC.md:24; SPEC.md:91 -->

rwpm reads the dll's version resource without Windows APIs. It is compatible when `ProductName` is `NeighTools` and the major version is 4. <!-- crates/rwpm-core/src/winhttp.rs:20-23, 99-107, 178-202 -->

A compatible one is reused. rwpm reads `target_assembly` from the game folder's `doorstop_config.ini` (relative paths resolve from the game folder; `enabled=false` means no target). It passes that path as `RWPM_CHAIN_TARGET`, and the payload starts it after the redirect. <!-- crates/rwpm-core/src/winhttp.rs:157-176; crates/rwpm-core/src/launch.rs:211-213 -->

An incompatible foreign dll blocks OFFLINE launches with a plain message. LIVE launches are not affected. <!-- crates/rwpm-core/src/winhttp.rs:56-57, 138 -->

## RimWorld 1.7: startup hook

RimWorld 1.7 runs on Waylith, a CoreCLR (.NET 10) engine. <!-- SPEC.md:112 --> CoreCLR runs each assembly in the `DOTNET_STARTUP_HOOKS` env variable before the game's `Main`. The 1.7 spike showed the hook runs in RimWorld, and the env reaches the game through Steam's Linux wrapper chain. <!-- SPEC.md:114 -->

### The hook

Source: `payload/Rwpm.Payload.Hook/StartupHook.cs`. Target framework `net6.0`; assembly name `Rwpm.Payload.Hook`; no references to game assemblies. <!-- payload/Rwpm.Payload.Hook/Rwpm.Payload.Hook.csproj:3-8; SPEC.md:70 --> The runtime calls `StartupHook.Initialize()`. The type is in the global namespace, because the runtime looks it up by that exact name. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:5-21 -->

The mods redirect code is in `payload/Shared/ModsRedirect.cs`. Both payloads compile it in, so the 1.7 hook does the same reflection write as `Rwpm.Payload.dll`. <!-- payload/Shared/ModsRedirect.cs:1-3; SPEC.md:113 -->

### Inputs

| Env var | Meaning |
|---|---|
| `DOTNET_STARTUP_HOOKS` | Path to `Rwpm.Payload.Hook.dll`. rwpm prepends it to any existing value, with `:` on Linux and `;` on Windows. If the hook path contains the separator, an OFFLINE launch is refused and a LIVE launch starts without the hook. <!-- crates/rwpm-core/src/launch.rs:228-244, 247-248 --> |
| `RWPM_MODS_DIR` | The profile's `Mods` folder. OFFLINE only. <!-- crates/rwpm-core/src/launch.rs:236-241; SPEC.md:187 --> |
| `RWPM_LOG_DIR` | The profile folder. Every stored profile, LIVE and OFFLINE. Default gets no hook. <!-- crates/rwpm-core/src/launch.rs:209-211, 246; SPEC.md:57 --> |
| `RWPM_PAYLOAD_LOG` | Optional log file. rwpm sets it to `<profile>/payload.log`. <!-- crates/rwpm-core/src/launch.rs:245 --> |

### What `Initialize()` does

In order: <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:21-49 -->

1. Read `RWPM_PAYLOAD_LOG`. Log the pid and the name of the entry assembly.
2. **Check the process.** If the entry assembly is not `RimWorld`, return. .NET helper programs that the game starts inherit the env, and the hook leaves them alone. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:27-32; SPEC.md:188 -->
3. Return if both `RWPM_MODS_DIR` and `RWPM_LOG_DIR` are empty.
4. **Mods redirect**, if `RWPM_MODS_DIR` is set. Create the folder if it is missing, hook `AppDomain.AssemblyLoad`, then patch every assembly already loaded. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:51-68 -->
5. **Log redirect**, if `RWPM_LOG_DIR` is set. Call `Waylith.Logging.FileLog.SetDirectory(<profile>)` by reflection. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:72-90 -->

The mods step fails closed, as on 1.6: any exception writes a `FATAL` log line and ends the process with `Environment.FailFast`. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:114-119 -->

The log step runs after it. A failure there is only logged, and the game starts. <!-- payload/Rwpm.Payload.Hook/StartupHook.cs:44-48, 85-89 -->

### Why the hook also moves the log

Waylith ignores `-logFile`. Its `FileLog` keeps the first `SetDirectory` call and ignores later ones. Without the hook, it writes to Default's save folder, even with `-savedatafolder`. <!-- SPEC.md:116; SPEC.md:190 --> The hook calls `SetDirectory` before `Main`, so the log goes to `<profile>/Logs/Player.log`. The engine keeps the log before it as `Player-prev.log`. <!-- SPEC.md:116 -->

Waylith also writes the same messages to stdout, with ANSI colours and no dates. rwpm does not save that output. <!-- SPEC.md:117; SPEC.md:57 -->

### LIVE and OFFLINE on 1.7

| | LIVE | OFFLINE |
|---|---|---|
| Hook job | log redirect only | mods redirect and log redirect |
| Hook file missing | the game starts; its log goes to Default's `Logs/` folder | launch refused |

<!-- SPEC.md:57; crates/rwpm-core/src/launch.rs:215-244 -->

### What rwpm does not do on 1.7

There is no Doorstop, no `LD_PRELOAD`, no `winhttp.dll`, no `DOORSTOP_*` env, no restart trampoline and no `-logFile`. Steam's wrapper chain stays as given, because the env passes through it. <!-- SPEC.md:52; SPEC.md:187; crates/rwpm-core/src/launch.rs:191-213 -->

On Windows, Steam's `%command%` for 1.7 is one quoted `"<install>\RimWorld.exe"`, with no wrappers. <!-- SPEC.md:120 -->

### In-game Restart on 1.7

The Restart does not re-run argv[0]. `Waylith.RestartManager` starts the same program (`Environment.ProcessPath`) after shutdown, with the same args plus `-WaitForExitingPid=<old pid>`. The new process inherits the env. <!-- SPEC.md:115 --> So the hook runs again, and the redirect holds in the restarted game. <!-- SPEC.md:189; SPEC.md:120 -->

The replacement process is detached from its parent. `rwpm run` waits until no game process is left, by process name, so it keeps `run.lock` until the replacement exits. <!-- SPEC.md:191; crates/rwpm/src/run.rs:170-174; crates/rwpm-core/src/profile/running.rs:36-44 -->

## What was verified, and how

| Claim | Evidence |
|---|---|
| Linux recipe: guards unset, `DOORSTOP_ENABLED=1`, target set, preload by name, `SteamAppId` works without `steam_appid.txt`, Prepatcher reload, `FailFast` = exit 134 | T2 spike, 2026-10-11 (R20) <!-- SPEC.md:78 --> |
| Windows recipe: dll inert without args, restart needs the payload clear, `SteamAppId` works, `FailFast` = `0xC0000409` | T3 VM spike on 1.6.4871 rev590, 2026-10-11 (R21) <!-- SPEC.md:79 --> |
| Flatpak Steam: wrappers, env passes through, argv[0] = rwpm | VM test, Flatpak Steam 1.0.0.87, 1.6.4871 rev598, 2026-10-12 (R23) <!-- SPEC.md:81 --> |
| Linux end to end: OFFLINE launch, Restart keeps redirect, Prepatcher, helpers, Flatpak Steam Play + Restart | T17 <!-- SPEC.md:142 --> |
| Windows end to end: packaged `rwpm.exe`, redirect, Restart, guard, foreign dll reuse/block | T18 <!-- SPEC.md:143 --> |
| 1.7 startup hook: runs in RimWorld before `Main`, redirect set before `ModLister`, env survives Steam's Linux wrapper chain, a net8 helper loads the hook and exits 0 | Linux spike on 1.7.4976 rev1043, 2026-10-12 (R39) <!-- SPEC.md:114 --> |
| 1.7 on Linux: OFFLINE redirect and log in the profile; LIVE log in the profile, no `Mods/`; Default's log untouched | `rwpm run` on 1.7.4976 rev1043, 2026-10-12 (R43) <!-- SPEC.md:118 --> |
| 1.7 on Windows: OFFLINE redirect and log across in-game Restart; LIVE log only; Steam overlay works | VM, Steam launch options, 2026-10-12 (R45) <!-- SPEC.md:120 --> |
