# Profile files reference

Facts about the files and tables that profiles use. For the reasons, see [[Profiles and isolation]]. For the pack fields, see [[Modpack files]].

## What a profile isolates

| Isolated per profile | How |
|---|---|
| Saves, `Config/` (`ModsConfig.xml`, `Prefs.xml`, mod settings), scenarios, ideos, xenotypes | `-savedatafolder=<profile>/SaveData` |
| Game log, 1.6 | `-logFile <profile>/Player.log` |
| Game log, 1.7 | startup hook with `RWPM_LOG_DIR` → `<profile>/Logs/Player.log` |
| Mods folder (OFFLINE only) | payload redirect to `<profile>/Mods` (Doorstop on 1.6, startup hook on 1.7) |

| Shared by all profiles | Why |
|---|---|
| Unity PlayerPrefs (resolution, fullscreen) | Unity keeps them outside save data (on Windows in the registry). |
| `temporaryCachePath` | The game wipes it on exit. That is why only one profile may run at a time. |
| Workshop subscriptions | The game still lists subscribed items in OFFLINE. The pre-launch guard deals with this. |

Some mods may keep settings outside save data. rwpm does not follow those. This is an open question in the spec, not a tested fact.

## `profile.toml`

```toml
schema = 1
name = "My colony"        # display name; Rename changes only this
mode = "offline"          # "live" | "offline"

[[frozen_mods]]
folder = "2009463077"     # folder name in <profile>/Mods (= source folder name)
package_id = "brrainz.harmony"
source = "workshop"       # "workshop" | "local"
source_dir = "/…/steamapps/workshop/content/294100/2009463077"
copied_at = 2026-10-12T10:00:00Z
```

The example values are illustrative. A newer `schema` or an unknown field is an error, not a silent skip.

A profile that a modpack made also has a `[pack]` table and `schema = 3`. The profile folder then holds `pack.rimpack` and, with a cover, `cover.png`. See [[Modpack files]].

A new profile gets its folder by an atomic `create_dir` on a free id. `profile.toml` is written last, so a half-made profile is never listed. <!-- crates/rwpm-core/src/profile/store.rs:188-207, 209-262 -->

## `last-run.toml`

`rwpm run` writes `<profile>/last-run.toml` for every launch attempt.

```toml
time = 2026-10-12T10:00:00Z
started_by = "steam"   # steam | app | rimsort | other
outcome = "ok"         # ok | refused | failed
reason = ""            # plain words for refused / failed
exit = 0               # absent while the game runs
```

<!-- crates/rwpm-core/src/profile/last_run.rs:20-50 -->

- It is written when the game starts (no `exit`) and again at exit. Refused and failed runs are written at once.
- The write uses a temp file and a rename, so a reader never sees half a record. <!-- crates/rwpm-core/src/profile/last_run.rs:76-85 -->
- The GUI reads it to show "played … ago", who started the last run, and how it ended. An unreadable file reads as "no record".

On Windows, Steam sets `SteamGameId`, `SteamAppId` (294100) and `SteamClientLaunch=1` for the launched command (verified on a Windows 11 machine).

## Pre-launch guard

| Found as | Result |
|---|---|
| official or frozen copy | fine |
| workshop item, and the base id (without `_steam`) is frozen | fix: point the entry at the frozen id |
| workshop item | fix: copy it into the profile |
| only in `<install>/Mods` | fix: copy it into the profile |
| nowhere | listed as missing; the game turns it off itself |

| Button | Effect |
|---|---|
| Add to profile | Copy the mods in now (hidden temp folder, then rename), record each in `profile.toml` as it lands. <!-- crates/rwpm-core/src/profile/guard.rs:110-176 --> |
| Turn off | Remove those ids from the profile's `activeMods`. <!-- crates/rwpm-core/src/profile/guard.rs:178-187 --> |
| Launch anyway | Play with the workshop versions this time. |
| Cancel | Do not start the game. `rwpm run` exits 0 and records `refused`. <!-- crates/rwpm/src/run.rs:111-114 --> |

`RWPM_GUARD_CHOICE` (`add`, `off`, `launch`, `cancel`, `unavailable`) answers the dialog without showing it. The GUI's Play sets it to `launch`, because the app runs its own check first. <!-- crates/rwpm/src/guard.rs:18-19, 143-151; crates/rwpm/src/gui/update.rs:497-504 -->

## Copy settings groups

| Group | Files | Ticked by default |
|---|---|---|
| Mod list | `Config/ModsConfig.xml` | yes |
| Game settings | `Config/Prefs.xml`, `Config/KeyPrefs.xml` | yes |
| Mod settings | rest of `Config/` | yes |
| Creations | `Scenarios/`, `Ideos/`, `Xenotypes/`, `ExportedPawns/` | yes |
| Mod data | other top-level save-data folders | no |

<!-- crates/rwpm-core/src/profile/copy_settings.rs:14-20 -->
