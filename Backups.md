# Backups

A backup puts an OFFLINE profile into one file. The file name ends in `.rimrim`. Use a backup to keep a safe copy of a profile, or to move a profile to another computer. Backups are in version 1.11.0 and later.

A restore always makes a new profile. It never changes a profile that you already have.

## Make a backup

Close RimWorld first. Check the free space (see [Disk use](#disk-use)).

1. Select an OFFLINE profile.
2. Select **More → Back up…**.
3. Tick what goes in the backup. The mods and the settings of the profile are always in.
4. Select **Back up**. Choose a name and a folder for the file.

![Back up this profile](images/backup-dialog.png)

The app writes the file in the background. The bar at the bottom shows the progress. Other changes wait until it ends.

If something goes wrong, the app removes the half-written file. If a file with that name exists, it stays until the new backup is complete.

Only OFFLINE profiles can be backed up. A LIVE profile uses your Steam Workshop mods and holds none of its own. To back one up, first freeze its mods (see [[Profiles]]). **Back up…** is not in the menu of LIVE profiles or of Default.

### What you can tick

| Box | What it adds |
|---|---|
| **Saves** | The saves of the profile. This box starts ticked. Without it, the backup keeps only the game settings. |
| **Log files** | The log files of the profile. They help when you ask for support. |
| **Game files, version …** | The stored game version that the profile plays (see [[Game versions]]). This box starts unticked. It shows only when the profile plays a stored version. |

## Restore a backup

1. Under the profile list, select **Restore backup…**. Choose the `.rimrim` file.
2. Read the question. Change the name of the new profile if you want.
3. Select **Restore**.

![Restore a backup](images/restore-dialog.png)

The new profile appears in the list and is selected. The question and the line at the bottom also tell you about anything that the app could not restore (see [Game files](#game-files)).

Restore stops while RimWorld runs, and while another long task runs.

## Share a backup

A backup holds other people's mods. The app shows this note before every backup and every restore:

> Check each mod's licence or ask its author before you share this backup.

A backup that holds game files holds RimWorld's own files. The app shows this note too:

> This backup holds RimWorld's game files. Do not share it.


## Game files

A backup can hold the game version that the profile plays. Restore treats it like this:

- **The computer has no game version with that name.** Restore stores it. The profile plays it.
- **The computer has that game version.** Restore keeps its own copy and does not read the one in the backup. If the two copies differ, the app tells you.
- **The backup holds game files for another system**, for example Windows files on a Linux computer. Restore does not store them. The profile still names that game version, so the app tells you to capture it or to choose another one.
- **The backup holds no game files, and the computer has no such game version.** The profile still names it. The app tells you to capture it or to choose another one.

Restore never replaces a game version that is stored already.

## Open a backup from your file manager

Double-click a `.rimrim` file. The app opens with the question from **Restore backup…** on the screen.

| System | How |
|---|---|
| Windows, installer | The installer ties `.rimrim` files to the app. |
| Windows, zip | Not set up. Use **Restore backup…**. |
| Linux, tar.gz | Run `./install-desktop-entry.sh`. It adds the app to your menu and ties `.rimrim` files to it. `./install-desktop-entry.sh --remove` undoes both. |
| Linux, AppImage | Your AppImage tool (for example AppImageLauncher) sets it up when it adds the app to your menu. Without such a tool, use **Restore backup…**. |
| macOS | Not supported yet. Use **Restore backup…**. |

If the app is already open, the file opens in that window. The app never opens a second window for a file. On some Linux desktops the window only flashes in the taskbar instead of coming to the front.

If the open window is busy, it keeps its work and shows a notice. It is busy during first-run setup, while a question is open, and while a job runs. Open the file again when the window is free.

## Disk use

The file holds the mods and the settings, and the boxes that you tick. The app compresses the data. Mods and game files often compress little. Plan for the size of the profile, plus the size of the game if you tick the game files.

The app checks the free space before it starts. It tells you if there is not enough. A restore needs the size that the file declares, plus 10 %.

## Known limits

- A mods folder, a save folder or a log folder that holds a link cannot be backed up. A file whose name has `\` or `:` cannot be backed up either. The app names the files.
- In the game files, a link that points outside the game folder is left out of the backup. Steam makes some of these on Linux. The app names them after the backup.
- A backup cannot be larger than 128 GB, and cannot hold more than 2 million files and folders.
- The first-run setup comes first. When you start the app for the first time, finish the setup, then select **Restore backup…**. A backup that you opened with a double-click is not kept through the setup.

## What was tested

| Platform | Tested |
|---|---|
| All | Automated tests make a backup and restore it. They also feed restore damaged and hostile files: paths that leave the profile, links, bad folder names, files that claim a wrong size, repeated names. Each one is refused and leaves nothing behind. |
| Linux | The script `install-desktop-entry.sh` ran against a scratch home folder: the file type, the default app and `--remove` all worked. |
| Windows | The installer script compiles. It has **not** been run on a Windows computer. |
| Not tested | A double-click on a `.rimrim` file, building the AppImage, and macOS. |

See also [[Profiles]], [[Game versions]], [[Install]] and, for developers, [[Backup files]].
