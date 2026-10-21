# Modpack files

This page is for modders and developers. It describes the `.rimpack` file, the checks that open makes before it writes anything, how a profile remembers its pack, and how reset and the offline question work. For how to use modpacks, see [[Modpacks]]. For the big picture, see [[How it works]].

## The file

A `.rimpack` file is a tar archive compressed with zstd. The order of the entries is fixed. <!-- crates/rwpm-core/src/modpack/pack.rs -->

```
pack.rimpack
├── rimpack.toml        first entry
├── cover.png           second entry, only when the pack has a cover
└── SaveData/…          settings, creations and saves that were ticked
```

`rimpack.toml` comes first, and the cover second, so the app can show the Open question without unpacking anything. `ModsConfig.xml` is always in, as `SaveData/Config/ModsConfig.xml`. It is the load order. The `[[mods]]` list is for the preview and for fetching, not for the order.

### `rimpack.toml`

An unknown field, or a `schema` newer than the app reads, is an error. <!-- crates/rwpm-core/src/modpack/file.rs -->

| Field | Meaning |
|---|---|
| `schema` | `1`, `2` when the pack has a cover, or `3` when it lists single settings or creations. |
| `created_at`, `rwpm_version` | When and by which version of the app the file was made. |
| `name`, `description` | Text for people. At most 100 and 2000 characters. The description is Markdown source. |
| `game_version`, `dlc` | The game version, and the package ids of the expansions the pack needs. |
| `start_save`, `collection_url` | The save to start from, and a link to a Steam collection. |
| `cover` | `"cover.png"` when the pack has a cover. Needs `schema = 2`. |
| `uncompressed_bytes`, `entry_count` | Bytes of all files, and the number of entries, after `rimpack.toml`. The cover counts. Open enforces both. |
| `includes` | `mod_settings`, `creations`, `game_settings` and the list of `saves`. Schema 3 adds the optional `mod_settings_only` and `creations_only`. See below. |
| `[[mods]]` | For each mod: `package_id`, `name`, and when known `workshop_id`, `url`, `time_updated`, `version`. At most 5000 mods. |

The app writes the lowest schema that holds the content. A pack without a cover or a picked list is schema 1, so builds from before covers still open it.

### Picked lists

`mod_settings_only` and `creations_only` narrow a group that is ticked. <!-- crates/rwpm-core/src/modpack/file.rs; crates/rwpm-core/src/modpack/pack.rs -->

| Field | Holds |
|---|---|
| `mod_settings_only` | Names of entries directly in `Config/`, for example `Mod_1235181370_DesignatorShapes.xml`. An entry can be a folder. |
| `creations_only` | Paths below `SaveData/`, for example `Scenarios/Hard.rsc`. |

Without a list, the group is whole. A list is checked when the file is read:

- It needs `schema = 3` and its group ticked.
- It is not empty, holds at most 5000 names, and each name is at most 512 characters.
- No name is listed twice, and each one is inside its own group.

The app does not write a list that names everything the group holds. Such a pack stays schema 1 or 2.

## The cover

| Step | Limit |
|---|---|
| The creator picks a file | PNG or JPEG, at most 32 MiB. It is decoded with a ceiling of 8192 pixels on an edge and 512 MB of memory. <!-- crates/rwpm-core/src/modpack/cover.rs --> |
| It goes into the pack | Shrunk to fit 1024 pixels and written as PNG. At most 2 MiB, or the pack is not made. |
| A pack is read | The entry is at most 2 MiB. It is decoded with a ceiling of 2048 pixels on an edge and 64 MB of memory. Only a 512-pixel PNG thumbnail is kept. |

The second row is the defence against a small file that decodes to a huge picture. The format is checked from the first bytes, and not from the extension.

## What open checks

A `.rimpack` file is made to be shared, so open treats it as untrusted. <!-- crates/rwpm-core/src/modpack/unpack.rs; crates/rwpm-core/src/modpack/entry.rs -->

| Check | What it stops |
|---|---|
| An entry name is `rimpack.toml`, `cover.png` at the root, or a plain file below `SaveData/`. No absolute path, no `..`, no `\`, no `:`. | A file written outside the new profile. |
| Only regular files. A link or a special file is refused. | A link written early that redirects a later entry. |
| A file below `SaveData/` has one of the extensions `xml`, `rsc`, `rid`, `xtp`, `json`, `txt`, `ini`, and the manifest lists it. | A library or a script in a pack. |
| The declared bytes and entries. Open checks the free space first, stops as soon as the stream passes either number, and needs an exact match at the end. A ceiling of 8 GiB and 200,000 entries applies whatever the manifest says. | A tiny file that expands until the disk is full, and a truncated file. |
| Files are created new. A repeated name is refused. | A later entry that overwrites an earlier one. |
| The listed saves are the saves that are in the file. The same holds for a picked list: the entries it names are the entries that are in the file. | A manifest that lies about its content. |
| Every string is checked: no control characters, a length limit, links that are `http` or `https` only. | Text that later becomes a folder name, a command line or a link. |

One bad entry refuses the whole open, and the new profile folder is removed. Open never writes a load order of its own. It extracts the one in the file.

## How a profile remembers its pack

Open copies the `.rimpack` into the new profile folder as `pack.rimpack`, with `reflink` where the file system allows it. It writes the thumbnail as `cover.png` beside `profile.toml`. Then it writes `profile.toml` last, with a `[pack]` table. <!-- crates/rwpm-core/src/profile/file.rs -->

```toml
schema = 3
name = "Ironman run"
mode = "live"

[pack]
name = "Ironman"          # as the pack named itself
description = "# Hard mode\n\n- no saves"
has_cover = true
imported_at = 2026-10-21T12:00:00Z
declined_offline = true   # only after "Not now"
```

The paths are fixed, so the table holds none. The profile `schema` is 3 only while `[pack]` is there. Without it the file is written as schema 2 (pinned to a game version) or 1, so a profile that is not from a pack stays readable by older builds. An older build refuses a schema 3 file.

**Copy profile…** drops `[pack]`, `pack.rimpack` and `cover.png`. The space estimate for an open counts the size of the pack file, because the copy may cost real bytes.

## Reset

**Reset to pack…** reads `pack.rimpack` with the same unpack code as open, into a `reset-staging` folder in the profile. Then it merges. <!-- crates/rwpm-core/src/modpack/reset.rs -->

1. Plan: refuse Default, a profile with no `[pack]`, and a missing `pack.rimpack`. When the player ticks the saves, check the free space.
2. For an OFFLINE profile, list the pack mods that have no entry in `frozen_mods`, matched by package id without regard to case. If any are missing, apply refuses and changes nothing. A pack lists mods and does not hold them.
3. Apply: refuse while a game runs. Unpack into the staging folder. Saves are read and checked, but written only when the player ticked the box.
4. Merge each file of the staging folder into `SaveData/`. A file with the same bytes stays. A different file goes through the `Trash` trait first, then the new one is renamed into place.
5. Remove the staging folder, also on failure.

A failure part-way can leave a mix of old and pack files. Whatever was replaced is in the recycle bin.

## The offline question

A pack opened through the Steam client leaves the profile LIVE. `pack-subscriptions.toml` lists the Workshop ids that the open subscribed the player to. <!-- crates/rwpm-core/src/fetch/record.rs -->

The window looks every 15 seconds, and when the profile is selected, at Steam's `appworkshop_294100.acf`. The pack counts as synced when, for every recorded id:

- the id is in `WorkshopItemsInstalled`,
- its `manifest` in `WorkshopItemDetails` equals `latest_manifest` (or the details have no `latest_manifest`), and
- the folder `<workshop>/<id>` exists.

If that holds, a banner offers **Take offline…**. It starts the same flow as **Go offline**. **Not now** sets `declined_offline` in `[pack]`. The question applies only to a LIVE profile that has `[pack]`. <!-- crates/rwpm/src/gui/pack_sync.rs -->

The first two rules come from the structure of a real manifest. Steam's exact writes during a download are not documented, so a late or missing banner is possible. **Go offline** always works.

## Where the code is

| Part | File |
|---|---|
| Manifest, entry rules | `crates/rwpm-core/src/modpack/file.rs`, `entry.rs` |
| Cover | `crates/rwpm-core/src/modpack/cover.rs` |
| Pack, open, reset | `crates/rwpm-core/src/modpack/pack.rs`, `unpack.rs`, `reset.rs` |
| Pack origin in the profile | `crates/rwpm-core/src/profile/file.rs`, `store.rs` |
| Steam's manifest, the synced check | `crates/rwpm-core/src/builds/acf.rs`, `fetch/record.rs` |
| Dialogs and jobs | `crates/rwpm/src/gui/modpack.rs`, `modpack_open.rs`, `pack_reset.rs`, `pack_sync.rs` |

See also [[Backup files]] and [[Profiles and isolation]].
