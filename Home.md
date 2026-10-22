# RimWorld Profile Manager

RimWorld Profile Manager keeps separate RimWorld profiles. Each profile has its own saves, settings and mod list. Playing one profile never changes another.

![The main window](images/main-default.png)

## Start here

- [[Install]]: get the app on Windows, Linux or a Mac, and which file to pick.
- [[First start]]: find the game and make your first profile.

## Do a task

- [[Profiles]]: make, copy, freeze and delete profiles.
- [[Play from Steam]]: start a profile with Steam's Play button.
- [[RimSort]]: start profiles from RimSort.
- [[Updates]]: find out when a new version is out, and install it from the app.
- [[Game versions]]: keep 1.6 and 1.7 side by side, without a new download each time.
- [[Backups]]: keep a safe copy of an OFFLINE profile, or move it to another computer.
- [[Modpacks]]: share a mod list in one file, and reset a profile to its pack.
- [[MCP]]: let an AI agent look at your profiles and make, copy and rename them.

## Look it up

- [[Settings]]: game folder, Steam folder, profiles folder and the update check.
- [[Health and mod list]]: what the health checks and the mod list show.
- [[Game versions reference]]: disk use, where the versions are kept, limits and what was tested.
- [[Troubleshooting]]: messages, logs and how to remove the app.
- [[Profile files reference]]: what a profile isolates, `profile.toml`, `last-run.toml`, the launch guard and the copy groups.
- [[Packaging reference]]: the bundle, the Windows installer, the Flatpak layouts and the RimSort fields.
- [[Release process]]: how a release is built and published.
- [[Backup reference]]: the boxes, game files in a backup, the file-manager set-up, disk use and limits.
- [[Backup files]]: the `.rimrim` file, the checks that restore makes, and how the file type is registered.
- [[Modpack reference]]: the boxes, the Markdown, the size limits and what a modpack cannot do.
- [[Modpack files]]: the `.rimpack` file, the cover, the checks that open makes, reset, and the offline question.

## Understand it

- [[RimWorld 1.7]]: what changes on the new game version.
- [[How it works]]: the end-to-end flow, the code layout, and how one window serves every launch.
- [[Profiles and isolation]]: save folders, LIVE and OFFLINE, freezing, the launch guard.
- [[Doorstop and the payload]]: how the OFFLINE mods redirect is loaded on Linux and Windows, and on RimWorld 1.7.
- [[RimWorld startup]]: the parts of the game's start-up and restart that the app hooks into.
- [[Packaging and platforms]]: builds, Flatpak, AppImage, the installer, deb, rpm and AUR packages, macOS, self-update, releases and RimSort.

The last five pages are for modders and developers.

## Words this guide uses

| Word | Meaning |
|---|---|
| Profile | One set of saves, settings and a mod list. |
| LIVE | The profile uses your Steam Workshop mods. Mod updates on Steam reach this profile. |
| OFFLINE | The profile keeps private copies of its mods. Workshop updates do not change them. |
| Default | The game as it is without this app: its usual saves and settings. Steam Cloud keeps syncing it. |
| Freeze | Make private copies of a profile's mods, so the profile can be OFFLINE. |
| Backup | One `.rimrim` file that holds an OFFLINE profile. Restore makes a new profile from it. |
| Modpack | One `.rimpack` file that names the mods of a profile, with a description and a cover. It holds no mods. Opening it makes a new profile. |
