# Game versions reference

Facts about stored game versions. For the steps, see [[Game versions]].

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

See also [[Game versions]] and [[RimWorld 1.7]].
