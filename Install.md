# Install

Get the newest release from the **Releases** page of this repository. Each release has four files.

| System | File | Use it when |
|---|---|---|
| Windows | `rwpm-<version>-windows-x86_64-setup.exe` | You want a Start menu entry and an uninstaller. |
| Windows | `rwpm-<version>-windows-x86_64.zip` | You want to keep the app in a folder of your choice. |
| Linux | `rwpm-<version>-x86_64.AppImage` | You want one file that runs on most distributions. |
| Linux | `rwpm-<version>-linux-x86_64.tar.gz` | You want the app in a folder of your choice. |

## Windows: installer

1. Run `…-setup.exe`. Windows can show "Windows protected your PC", because the file is not signed. Select **More info**, then **Run anyway**.
2. Accept the licence and keep the folder, or choose a different one.
3. Select **Install**, then **Finish** to start the app.

The installer does not need administrator rights. It installs to `%LOCALAPPDATA%\Programs\RimWorld Profile Manager` and adds **RimWorld Profile Manager** to the Start menu. It also makes `.rimrim` backup files open in the app (see [[Backups]]). The uninstaller removes that link.

To update, run the setup file of the new version. It installs into the same folder. Close the app and RimWorld first. If one of them is open, the installer asks you to close it.

## Windows: zip

1. Extract the zip to a folder that you keep, for example `C:\Games\RimWorld Profile Manager`.
2. Start `rwpm.exe` in that folder.

Do not move the folder after you set up Steam or RimSort. They point to `rwpm.exe` in that folder.

## Linux: AppImage

1. Make the file executable: `chmod +x rwpm-<version>-x86_64.AppImage`.
2. Start it.

The AppImage copies a small launcher into the app's data folder each time it starts. Steam and RimSort use that copy, so you can move or replace the AppImage file.

`.rimrim` backup files open in the app when your AppImage tool (for example AppImageLauncher) adds it to your menu. See [[Backups]].

## Linux: tar.gz

1. Extract the archive to a folder that you keep.
2. Start `rwpm` in that folder.
3. To add the app to your desktop menu, run `./install-desktop-entry.sh`. This also makes `.rimrim` backup files open in the app (see [[Backups]]). To remove the entry and the file type, run `./install-desktop-entry.sh --remove`.

## Where your data is

Profiles, saves and settings are in the app's data folder. Removing or updating the app does not change them.

| System | Data folder |
|---|---|
| Windows | `%LOCALAPPDATA%\RimWorld Profile Manager` |
| Linux | `~/.local/share/RimWorld Profile Manager` |
| Linux, RimWorld in Flatpak Steam | `~/.var/app/com.valvesoftware.Steam/data/RimWorld Profile Manager` |
