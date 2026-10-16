# Backup files

This page is for modders and developers. It describes the `.rimrim` file that **Back up…** writes, the checks that restore makes before it writes anything, and how the file type is registered on each system. For how to use backups, see [[Backups]]. For the big picture, see [[How it works]].

## The file

A `.rimrim` file is a tar archive compressed with zstd (level 3). The order of the entries is fixed. <!-- crates/rwpm-core/src/backup/pack.rs; SPEC.md V82 -->

```
backup.rimrim
├── rimrim.toml                 first entry
├── profile/Mods/…
├── profile/SaveData/…          only SaveData/Config/ when Saves is off
├── profile/logs/…              Player.log, Player-prev.log, payload.log, rwpm.log, Logs/
├── build/<key>/…               only with game files: files, then links, then build.toml
└── profile/profile.toml        last entry
```

`rimrim.toml` comes first, so the app can read the manifest for the Restore question without unpacking anything. `profile.toml` and `build.toml` come last, so a half-unpacked profile or build never looks whole. <!-- SPEC.md V82 -->

### `rimrim.toml`

An unknown field, or a `schema` newer than the app reads, is an error. <!-- crates/rwpm-core/src/backup/file.rs -->

| Field | Meaning |
|---|---|
| `schema` | `1` |
| `created_at`, `rwpm_version` | When and by which version of the app the file was made. |
| `name`, `mode` | The profile's name. `mode` is always `"offline"`. |
| `game_build`, `game_version` | The stored game version key and its `Version.txt`, when the profile has one. |
| `os`, `arch` | `std::env::consts::OS` and `ARCH` of the computer that made the file. |
| `uncompressed_bytes`, `entry_count` | Bytes of all files, and the number of entries, after `rimrim.toml`. Restore enforces both. |
| `includes` | `saves`, `logs`, `build`: what the player ticked. |
| `notice_mods`, `notice_game` | The two sharing notes, word for word. |

The mod list is not in the manifest. The `profile.toml` in the file is the only source, and restore reads it with the same parser as any profile. <!-- SPEC.md V74 -->

## What restore checks

A `.rimrim` file is made to be shared, so restore treats it as untrusted. Each check stops a different attack. <!-- crates/rwpm-core/src/backup/unpack.rs; crates/rwpm-core/src/backup/entry.rs -->

| Check | What it stops |
|---|---|
| An entry name must start with `rimrim.toml`, `profile/` or `build/<key>/`. No absolute path, no `..`, no `\`, no `:`. <!-- SPEC.md V73 --> | A file written outside the new profile. |
| Only regular files and folders. Symlinks are allowed only below `build/<key>/`. Hardlinks and special files are refused. <!-- SPEC.md V73 --> | A link written early that redirects a later entry. |
| A link in a build points to `../` (as many as its folder is deep), then plain names. Nothing steps up after a name. All links are made last, and nothing is written through a link. <!-- SPEC.md V73 --> | A chain of links that climbs out of the build. |
| Each mod folder name in `profile.toml` is one plain name, and a real folder in the file. <!-- SPEC.md V74 --> | **Refresh** joins that name onto paths, so `../x` would leave the profile. |
| The declared bytes and entries: restore checks the free space first, stops as soon as the stream passes either number, and needs an exact match at the end. A ceiling of 128 GB and 2 million entries applies whatever the manifest says. <!-- SPEC.md V75 --> | A tiny file that expands until the disk is full, and a truncated file. |
| Files are created new. A repeated name is refused. <!-- SPEC.md V73 --> | A later entry that overwrites an earlier one. |
| Nothing may follow `profile.toml`. <!-- SPEC.md V82 --> | An unfinished unpack that looks complete. |
| Modes are reduced to 644 or 755. The modified time is kept. | A setuid file. RimWorld lists saves by their modified time, so it must survive. |

One bad entry refuses the whole restore, and the new profile folder is removed. <!-- SPEC.md V76 -->

## Restore

1. Take `run.lock` and refuse while a game runs. <!-- SPEC.md V79 -->
2. Read the manifest. Check the free space and the ceiling. Decide what to do with the game files (store, keep, skip).
3. Claim a new profile id, exactly as **Copy profile…** does. Unpack into that folder. Write `profile.toml` last. Remove the folder on any error. <!-- SPEC.md V76 -->
4. Game files unpack to `<builds>/.staging-restore-<id>`. Links are made, the folder is checked as a game folder, and then it is renamed to its key. A stored build is never overwritten. If the files are unusable, the profile is still restored and a note says so. <!-- SPEC.md V77 -->

A build for another `os` or `arch` is skipped, and its entries are never read. <!-- SPEC.md V78 -->

## Backup

1. Take `run.lock`, refuse while a game runs, and walk the profile again. The totals in `rimrim.toml` then match the bytes that are written.
2. Refuse a profile that holds a link or a special file in `Mods`, saves or logs, and any name that restore would refuse. <!-- SPEC.md V84 -->
3. In the game files, keep a safe relative link. Skip an absolute link (for example `libvulkan.so` pointing into Steam's runtime) and report it. <!-- SPEC.md V73; V84 -->
4. Write to `.<name>.tmp` beside the target, then rename it. A failed backup removes the temp file. <!-- SPEC.md V81 -->

Headers carry no owner, group or user name, because the file may be shared. The modified time is kept.

## Registering the file type

| System | What the packaging does |
|---|---|
| Windows installer | Writes `HKCU\Software\Classes\.rimrim` = `rwpm.backup`, with an icon and an open command `"…\rwpm.exe" "%1"`. The uninstaller removes `.rimrim` only if it still names `rwpm.backup`. <!-- packaging/windows/rwpm.nsi --> |
| Linux tar.gz | `install-desktop-entry.sh` installs `rwpm-mime.xml` as `~/.local/share/mime/packages/rwpm.xml` (type `application/x-rimrim`, glob `*.rimrim`). The menu entry has `MimeType=application/x-rimrim;` and `Exec=… %f`. <!-- packaging/linux/ --> |
| AppImage | The desktop file has the same `MimeType` and `%f`. The AppDir holds `usr/share/mime/packages/rwpm.xml` for the player's AppImage tool. <!-- scripts/appimage.sh --> |
| macOS | Nothing yet. Finder gives an opened file to an app as an Apple Event, not as a command-line argument, and the app does not handle that event. Tracked as task T76. <!-- SPEC.md V83 --> |

`rwpm <file>.rimrim` opens the window on the Restore question. Only an existing file whose name ends in `.rimrim` counts. Any other word is still an unknown command. <!-- crates/rwpm/src/main.rs --> A second window is allowed. `run.lock` and the id claim keep two restores apart. First-run setup takes over the start-up file.

## Where the code is

| Part | File |
|---|---|
| Manifest, entry rules | `crates/rwpm-core/src/backup/file.rs`, `entry.rs` |
| Backup | `crates/rwpm-core/src/backup/pack.rs` |
| Restore | `crates/rwpm-core/src/backup/unpack.rs` |
| Dialogs and jobs | `crates/rwpm/src/gui/backup.rs`, `dialogs.rs` |
| File type | `packaging/windows/rwpm.nsi`, `packaging/linux/`, `scripts/appimage.sh` |

See also [[Packaging and platforms]] and [[Profiles and isolation]].
