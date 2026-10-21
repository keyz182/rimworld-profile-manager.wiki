# RimWorld Profile Manager

RimWorld Profile Manager keeps separate RimWorld profiles. Each profile has its own saves, settings and mod list. Playing one profile never changes another.

![The main window](images/main-default.png)

## Pages

1. [[Install]]: get the app on Windows or Linux.
2. [[First start]]: find the game and make your first profile.
3. [[Profiles]]: LIVE, OFFLINE and Default, and how to make, copy and delete profiles.
4. [[Play from Steam]]: start a profile with Steam's Play button.
5. [[RimSort]]: start profiles from RimSort.
6. [[Health and mod list]]: find and fix problems in a profile.
7. [[Settings]]: game folder, Steam folder and profiles folder.
8. [[Troubleshooting]]: messages, logs and how to remove the app.
9. [[RimWorld 1.7]]: what changes on the new game version.
10. [[Game versions]]: keep 1.6 and 1.7 side by side, without a new download each time.
11. [[Backups]]: keep a safe copy of an OFFLINE profile, or move it to another computer.
12. [[Modpacks]]: share a mod list in one file, and reset a profile to its pack.

## For developers

How the app works inside, for modders and developers:

1. [[How it works]]: the end-to-end flow and the code layout.
2. [[Profiles and isolation]]: save folders, LIVE and OFFLINE, freezing, the launch guard.
3. [[Doorstop and the payload]]: how the OFFLINE mods redirect is loaded on Linux and Windows, and on RimWorld 1.7.
4. [[RimWorld startup]]: the parts of the game's start-up and restart that the app hooks into.
5. [[Packaging and platforms]]: builds, Flatpak, AppImage, the installer, releases and RimSort.
6. [[Backup files]]: the `.rimrim` file, the checks that restore makes, and how the file type is registered.
7. [[Modpack files]]: the `.rimpack` file, the cover, the checks that open makes, reset, and the offline question.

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
