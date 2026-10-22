# Packaging and platforms

This page covers how rwpm is built and shipped, how it adapts to Flatpak Steam and AppImage, and how it integrates with RimSort. For installing rwpm as a player, see [[Install]]. For RimSort use, see [[RimSort]].

## The bundle

Every OS has one bundle. Its layout and build steps are in [[Packaging reference]]. The folder layout is part of the contract: `rwpm` finds the payloads and Doorstop beside its own executable.

## Why the Linux build uses glibc 2.28

A Linux bundle built on a current distro once linked newer glibc symbol versions (`GLIBC_2.44`). It then failed on an Ubuntu 26.04 host with "GLIBC_2.44 not found".

So the Linux `rwpm` must need glibc 2.28 or older. That is the base of Steam's soldier runtime; the game itself needs 2.15.

`package.sh linux`:

1. builds in `registry.gitlab.steamos.cloud/steamrt/soldier/sdk@sha256:…` (Debian 10, glibc 2.28); <!-- scripts/package.sh:9-11 -->
2. installs rustup in a cache folder inside the container if needed, using the toolchain pinned in `rust-toolchain.toml` (1.97.0); <!-- scripts/package.sh:43-54; rust-toolchain.toml -->
3. runs `objdump -T` on the result and fails if any `GLIBC_x.y` symbol is newer than 2.28. <!-- scripts/package.sh:56-65 -->

## Linux desktop entry

`install-desktop-entry.sh` adds a menu entry, icons and the `.rimrim` file type (`rwpm-mime.xml`) below `${XDG_DATA_HOME:-~/.local/share}` for the current user. The entry has `MimeType=application/x-rimrim;` and `Exec=… %f`. `--remove` takes everything out. Run it again after moving the folder. The script refreshes the desktop's type and menu caches when `update-mime-database` and `update-desktop-database` exist. <!-- packaging/linux/install-desktop-entry.sh --> See [[Backup files]].

## Launcher copies

Two Linux setups need a copy of the launcher at a fixed path:

- **Flatpak Steam** cannot see most of the host home.
- **AppImage** files are mounted at a new temporary path on each run, and unmounted when the AppImage exits.

In both cases the GUI copies four files to `<app data>/bin/`: <!-- crates/rwpm-core/src/flatpak.rs:16-29 -->

```
<app data>/bin/rwpm
<app data>/bin/payload/Rwpm.Payload.dll
<app data>/bin/payload/Rwpm.Payload.Hook.dll
<app data>/bin/doorstop/libdoorstop.so
```

`sync_launcher` copies only files whose bytes differ, each through a temp file and a rename, so a running copy keeps its file. File permissions are kept. <!-- crates/rwpm-core/src/flatpak.rs:29-48 -->

The Steam launch line, RimSort's `run_args` and the app's Play all name the copy.

If the copy fails, the app shows a notice. It refuses to copy the Steam line or export to RimSort, because the path it has would not work. The Steam guide shows the reason instead of the line. Play still works. <!-- crates/rwpm/src/gui/mod.rs:43-45, 66-77; crates/rwpm/src/gui/update.rs:546-549, 661-664 -->

## Flatpak Steam

Facts from a VM test (Ubuntu 26.04, Flatpak Steam 1.0.0.87, RimWorld 1.6.4871 rev598, 2026-10-12):

- In the sandbox, `$HOME` is `~/.var/app/com.valvesoftware.Steam`. The host home is not visible (only `/mnt`, `/media`, `/run/media`).
- In-sandbox XDG data and config are `…/data` and `…/config` below it.
- Env passes through `%command%` to the game.
- `%command%` wraps `start_RimWorld.sh` in the Steam Linux Runtime. See [[Doorstop and the payload]] for how rwpm handles the wrappers.

### Layout choice

rwpm picks one layout per process. The table is in [[Packaging reference]].

### Play with Flatpak Steam

A game started on the host cannot reach Flatpak Steam. So the app's Play runs rwpm inside Steam's sandbox: <!-- crates/rwpm-core/src/flatpak.rs:50-66; crates/rwpm/src/gui/update.rs:497-512 -->

```
flatpak run --command=<app data>/bin/rwpm \
  --env=RWPM_GUARD_CHOICE=launch --env=RWPM_STARTED_BY=app \
  com.valvesoftware.Steam run <profile-id> -- <game exe>
```

Known limitation: a RimSort-started game on the host fails `SteamAPI.Init`, so LIVE workshop mods are lost.

## AppImage

### At run time

An AppImage sets `APPDIR` to its mount folder, and every process it starts (Steam, the game) inherits it. So `APPDIR` alone does not prove rwpm runs from the AppImage. rwpm treats itself as inside the AppImage only when its own resolved executable path is under the resolved `APPDIR`. <!-- crates/rwpm-core/src/appimage.rs:9-23 -->

When it is, the GUI syncs the launcher copy to `<app data>/bin` and every launch line names the copy, never the mount path. <!-- crates/rwpm/src/gui/mod.rs:71-79 -->

The last AppImage started wins the copy. An older AppImage can downgrade it.

Live test (v1.1.0 release AppImage, native Steam, OFFLINE profile, 2026-10-12): Steam Play ran `<app data>/bin/rwpm`; the AppImage was closed and its mount gone before the in-game Restart; the redirect held for both loads; `last-run.toml` recorded `started_by = steam`, exit 0.

### Build

The build steps are in [[Release process]].

## Windows installer

The installer works per user and needs no administrator rights. Its properties are in [[Packaging reference]].

## deb, rpm and AUR

The Linux bundle also becomes a `.deb` and an `.rpm`. `scripts/deb-rpm.sh` stages the bundle, sets the version and runs nfpm with `packaging/linux/nfpm.yaml`. <!-- scripts/deb-rpm.sh; packaging/linux/nfpm.yaml:1-5 --> The app goes in `/opt/rwpm`, because it finds `payload/` and `doorstop/` beside its own file. `/usr/bin/rwpm` links to it. The packages add a menu entry, icons and the `.rimrim` and `.rimpack` file types. They are not signed.

Two AUR packages use the same layout: `rwpm-bin` installs the release tarball and `rwpm` builds the source of the release tag. The `PKGBUILD` files in `packaging/aur/` are templates. `scripts/aur.sh <version> --push` sets their version and checksums at each release. <!-- packaging/aur/README.md:1-20 -->

## Self-update

The app can look for a newer release and, for some installs, install it. It is off until the player turns it on. See [[Updates]] for what the player sees.

| Step | What happens |
|---|---|
| Check | `update_check` asks GitHub for the latest release on the chosen schedule (`Frequency`: Off, Daily, Weekly, Monthly) and remembers what was dismissed. The request goes through the shared HTTPS-only `http` helper. <!-- crates/rwpm-core/src/update_check.rs:38-65,284 --> |
| Kind | `install_kind` reads where the program runs to work out how this copy was installed. A copy owned by a package manager only tells the player about an update. `can_install` is true only when the kind can replace its own files and the release has the asset for that kind and a `SHA256SUMS` file. <!-- crates/rwpm-core/src/self_update.rs:114 --> |
| Download | **Install update** calls `download`. It saves the file in a `.rwpm-update` folder next to the install and checks it against the line for that file in `SHA256SUMS`. Nothing changes yet. <!-- crates/rwpm-core/src/self_update.rs:23-25,123 --> |
| Apply | **Restart now** calls `apply`, which puts the new files in place and says what to start next (a `Handoff`: program and arguments). The window refuses while a job or the game runs. <!-- crates/rwpm-core/src/self_update.rs:233; crates/rwpm/src/gui/updates.rs:165 --> |
| Start | `spawn` starts the handoff with `RWPM_AFTER_UPDATE=1` and the window exits. The variable stops the new app from handing its launch to the closing window (see [[How it works]], "One window per user"). <!-- crates/rwpm-core/src/self_update.rs:254-257 --> |
| Clean up | At start, `cleanup` removes what an earlier update left behind. <!-- crates/rwpm-core/src/self_update.rs:320 --> |

What `apply` does for each kind of install:

| Install | Apply |
|---|---|
| AppImage | Replaces the `.AppImage` file. |
| Portable (`.zip`, `.tar.gz`) | Replaces the files in the folder, and puts the old ones back if any step fails. There is no button if the folder is read-only. |
| Windows installer | The handoff is the new setup program, started with `/S /RELAUNCH`. It waits up to 30 seconds for the closing app, installs, and starts rwpm again, whether or not the install worked. <!-- packaging/windows/rwpm.nsi:77-92 --> |
| Package manager (AUR, deb, rpm) and macOS | `Error::Unsupported`: there is no button. The banner points to the package manager or the release page. |

## Release pipeline

Every push to `main` can make a release. See [[Release process]].

## RimSort integration

rwpm can export a profile as a RimSort **instance**. RimSort then launches the game through `rwpm run`. rwpm never edits RimSort's load order.

### Where and what

RimSort keeps instances in `<data-local>/RimSort/settings.json`. The fields that rwpm writes are in [[Packaging reference]].

### Safe write

1. **Consent.** The first export asks once; the answer is recorded in `consent.toml`. <!-- crates/rwpm/src/gui/update.rs:532-581; crates/rwpm-core/src/rimsort.rs:133-135 -->
2. **RimSort must be closed.** RimSort rewrites the whole file on save, so a running RimSort would undo the change.
3. **No change since planning.** If `settings.json` changed since the plan was made, the export stops. <!-- crates/rwpm-core/src/rimsort.rs:139-142 -->
4. **Backup.** The current file is copied to `<app data>/backups/rimsort/settings-<time>.json`. <!-- crates/rwpm-core/src/rimsort.rs:143, 310-323; crates/rwpm/src/gui/update.rs:564 -->
5. **Atomic replace.** Only the one instance is inserted; everything else keeps its value and order. The file is written as 4-space-indented JSON through a temp file and a rename. <!-- crates/rwpm-core/src/rimsort.rs:144-151, 298-329 -->

### Finding our own instances

One function, `rimsort::runs_profile`, decides whether an instance belongs to a profile. It accepts every `run_args` form rwpm has written, with and without `--from rimsort`. Export uses it to update in place; Move and the health check use it to find stale entries. <!-- crates/rwpm-core/src/rimsort.rs:248-253 --> Before that rule, a Move missed entries exported with `--from rimsort`.

## macOS

Each release has `rwpm-<version>-macos-arm64.zip`, built on a `macos-14` (Apple silicon) runner. It holds `RimWorld Profile Manager.app`, with `payload/` and `doorstop/` inside it. `PayloadFiles::beside` finds them from the app folder. The script writes `Info.plist` and signs the bundle ad hoc (`codesign --deep`), then zips it with `ditto`. There is no bundle icon yet. <!-- scripts/package.sh:84-89,165,175-213 -->

Parts that are not ready on macOS:

- `.rimrim` and `.rimpack` files do not open by double-click. Finder gives an opened file to an app as an Apple Event, and the app does not handle that event. Tracked in [issue #34](https://github.com/keyz182/rimworld-profile-manager/issues/34).
- There is no **Install update** button. The banner points to the release page (see [[Updates]]).
- steamcmd needs Rosetta 2 (see [[Modpacks]]).

The app is signed ad hoc only. Doorstop under SIP and entitlements were open questions when macOS was out of scope. This page records no answer to them.
