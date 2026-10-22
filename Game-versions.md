# Game versions

When you switch RimWorld between 1.6 and 1.7 in Steam, Steam downloads the whole game again. The app can keep a copy of each version instead. Each profile then uses the version you choose.

## Store a version

1. In Steam, open RimWorld's **Properties → Betas** and choose the branch you want to keep. Let the download finish.
2. Close RimWorld. In the app, select **Game versions** at the top, next to **Help** and **Settings**.
3. Select **Capture current game**.
4. Read the size and the free space in the question, then select **Store it**.
5. In Steam, switch back to your usual branch.

![The Game versions screen](images/game-versions.png)

![Store a copy of the game](images/capture-dialog.png)

The app copies the game in the background. A bar shows the progress. Other changes wait until the copying ends. The app copies the game only when Steam is not updating it. If the same version is stored already, the app copies nothing and tells you its name.

## Use a stored version in a profile

1. Select the profile.
2. Next to **Game version**, select **Change…**.
3. Choose a stored version, or **Steam install** to use the version Steam has now. Then select **Use it**.

The section then shows **Plays:** and the name of the version. The saves, settings and mods of the profile do not change.

![A profile's game version](images/game-version-row.png)

![Choose the game version](images/pick-version.png)

The profile starts its stored version from the app, from Steam's **Play** button and from RimSort. Two or more profiles can use the same stored version. They share one copy.

![A profile that uses a stored version](images/pinned-row.png)

**Default** always uses the Steam install, because it shares its saves with Steam Cloud.

![Default always uses the Steam install](images/default-steam-only.png)

### Older versions and your saves

If a profile has saves and you choose an older version, the app asks first. An older RimWorld may not load saves from a newer one. Select **Cancel** to keep the profile as it is.

![Change to an older version?](images/downgrade-question.png)

## Update a stored version

Steam can change a version that you stored. It can issue a new build with the same version number, you can add or remove an expansion, or you can switch to a different Steam branch. In these cases **Capture current game** offers **Update it**.

The app copies the new files first, then swaps them in. The old files stay until the new files are ready. If the update fails, the old files stay and still work. Profiles that use the version get the new files. Mods in the stored copy's `Mods` folder stay.

## Delete a stored version

1. Select **Game versions** at the top.
2. Select **Delete** next to the version, then **Delete it**.

The copy goes to the recycle bin. You cannot delete a version while a profile uses it. The list names those profiles. Change their version first. If the app cannot read the file of a profile, it cannot tell whether that profile uses the version. The list then names that profile and keeps **Delete** off. Repair or remove that profile first.

## Disk use

The app clones the game files where the file system can do it. Otherwise it makes a full copy. <!-- crates/rwpm-core/src/fs_copy.rs:47 -->

| File system | Space for one stored version |
|---|---|
| Can clone files (for example btrfs or XFS on Linux) | Almost none at first: 0 bytes of 1.69 GiB for RimWorld 1.7 in our tests. When Steam updates the game later, the stored copy keeps the old files and uses more space. |
| Cannot clone files (for example NTFS on Windows, or ext4 on Linux) | The full size of the game. A stored RimWorld 1.7 used 996 MB on Windows in our tests. |

### Where the versions are

The versions are in the `builds` folder inside your profiles folder. Each version has a folder named after it, for example `1.6.4871-rev598`.

| System | Default place |
|---|---|
| Linux | `~/.local/share/RimWorld Profile Manager/profiles/builds/` |
| Linux, Flatpak Steam | `~/.var/app/com.valvesoftware.Steam/data/RimWorld Profile Manager/profiles/builds/` |
| Windows | `%LOCALAPPDATA%\RimWorld Profile Manager\profiles\builds\` |
| macOS | `~/Library/Application Support/RimWorld Profile Manager/profiles/builds/` |

If you move the profiles folder in [[Settings]], the versions move with it. The size check for the move includes them.

## Known limits

- RimWorld must be closed. While it runs, **Capture current game** and **Delete** stay off, and the app says "RimWorld is running. Close it first." If the game starts later, the action stops at once.
- Steam must have finished its update. If Steam is still updating, the app says "Steam is updating". Try again in a minute.
- There is no cancel button. If you close the app during the copying, the old version stays safe. The app removes the partial copy when you open **Game versions** or capture again. Until then, it uses disk space.
- Steam and RimSort cannot start a profile during the copying. The start is refused with "another profile is already being launched or played; close it first". The **Play** button in the app waits and says that the app is busy.
- A stored version does not get Steam updates. To get a newer build, update the game in Steam. Then select **Capture current game** and **Update it**.
- The Steam overlay (Shift+Tab) does not open in a stored 1.6 on Windows. Tracked in [issue #5](https://github.com/keyz182/rimworld-profile-manager/issues/5).
- On Linux with a Wayland desktop, the Steam overlay does not open in RimWorld 1.7, stored or not. See [Steam overlay on Linux](RimWorld-1.7#steam-overlay-on-linux).
- Only a Steam install can be captured. Tracked in [issue #8](https://github.com/keyz182/rimworld-profile-manager/issues/8).

Workshop mods work in a stored version, also when you start it from the app.

## What was tested

| Platform | Tested |
|---|---|
| Linux | Steam on 1.6, profiles on a stored 1.7: started from the app and from Steam's **Play** button. |
| Windows | The same, on a Windows 11 test computer. |

See also [[RimWorld 1.7]].
