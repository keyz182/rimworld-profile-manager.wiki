# Game versions

When you switch RimWorld between 1.6 and 1.7 in Steam, Steam downloads the whole game again. The app can keep a copy of each version instead. Each profile then uses the version you choose. <!-- SPEC.md:42-45 -->

## Store a version

1. In Steam, open RimWorld's **Properties → Betas** and choose the branch you want to keep. Let the download finish.
2. In the app, select **Settings**.
3. Under **Game versions**, select **Capture current game**.
4. Check the size and the free space, then select **Capture**.
5. In Steam, switch back to your usual branch.

![Game versions in Settings](images/settings-game-versions.png)

The app copies the game only when Steam is not updating it. <!-- SPEC.md:185 --> If the same version is stored already, the app copies nothing. <!-- SPEC.md:180 -->

## Use a stored version in a profile

1. Select the profile.
2. Next to **Game version**, select **Change…**.
3. Choose a stored version, or **Steam install** to use the version Steam has now.

![A profile's game version](images/game-version-row.png)

![Choose the game version](images/pick-version.png)

The profile starts its stored version from the app, from Steam's **Play** button and from RimSort. <!-- SPEC.md:177-178; SPEC.md:182 --> Two or more profiles can use the same stored version. They share one copy. <!-- SPEC.md:180 -->

![A profile that uses a stored version](images/pinned-row.png)

**Default** always uses the Steam install, because it shares its saves with Steam Cloud. <!-- SPEC.md:181 -->

![Default always uses the Steam install](images/default-steam-only.png)

### Older versions and your saves

If a profile has saves and you choose an older version, the app asks first. An older RimWorld may not load saves from a newer one. Select **Cancel** to keep the profile as it is. <!-- SPEC.md:188 -->

![Change to an older version?](images/downgrade-question.png)

## Update a stored version

Steam can update the game but keep the same version number. When you capture again, the app offers to update the stored copy. Profiles that use it get the new copy. Mods in the stored copy's `Mods` folder stay. <!-- SPEC.md:187 -->

## Delete a stored version

Select **Delete** next to the version in **Settings**. The copy goes to the recycle bin. You cannot delete a version while a profile uses it. The app names those profiles. <!-- SPEC.md:181 -->

## Disk use

The app clones the game files where the file system can do it. Otherwise it makes a full copy. <!-- crates/rwpm-core/src/fs_copy.rs:47 -->

| File system | Space for one stored version |
|---|---|
| Can clone files (for example btrfs or XFS on Linux) | Almost none at first: 0 bytes of 1.69 GiB for RimWorld 1.7 in our tests. When Steam updates the game later, the stored copy keeps the old files and uses more space. <!-- SPEC.md:111 --> |
| Cannot clone files (for example NTFS on Windows, or ext4 on Linux) | The full size of the game. A stored RimWorld 1.7 used 996 MB on Windows in our tests. <!-- SPEC.md:124 --> |

## Known limits

- The Steam overlay (Shift+Tab) does not open in a stored 1.6 on Windows. Tracked in [issue #5](https://github.com/keyz182/rimworld-profile-manager/issues/5). <!-- SPEC.md:57 -->
- On Linux with a Wayland desktop, the Steam overlay does not open in RimWorld 1.7, stored or not. See [Steam overlay on Linux](RimWorld-1.7#steam-overlay-on-linux). <!-- SPEC.md:58; SPEC.md:125 -->
- Only a Steam install can be captured. Tracked in [issue #8](https://github.com/keyz182/rimworld-profile-manager/issues/8). <!-- SPEC.md:47 -->

Workshop mods work in a stored version, also when you start it from the app. <!-- SPEC.md:179 -->

## What was tested

| Platform | Tested |
|---|---|
| Linux | Steam on 1.6, profiles on a stored 1.7: started from the app and from Steam's **Play** button. <!-- SPEC.md:124 --> |
| Windows | The same, on a Windows 11 test computer. <!-- SPEC.md:124 --> |

See also [[RimWorld 1.7]] and [[Settings]].
