# Backups

A backup puts an OFFLINE profile into one file. The file name ends in `.rimrim`. Use a backup to keep a safe copy of a profile, or to move a profile to another computer. Backups are in version 1.11.0 and later.

A restore always makes a new profile. It never changes a profile that you already have.

## Make a backup

Close RimWorld first. Check the free space (see [[Backup reference]]).

1. Select an OFFLINE profile.
2. Select **More → Back up…**.
3. Tick what goes in the backup (see [[Backup reference]]). The mods and the settings of the profile are always in.
4. Select **Back up**. Choose a name and a folder for the file.

![Back up this profile](images/backup-dialog.png)

The app writes the file in the background. The bar at the bottom shows the progress. Other changes wait until it ends.

If something goes wrong, the app removes the half-written file. If a file with that name exists, it stays until the new backup is complete.

Only OFFLINE profiles can be backed up. A LIVE profile uses your Steam Workshop mods and holds none of its own. To back one up, first freeze its mods (see [[Profiles]]). **Back up…** is not in the menu of LIVE profiles or of Default.

## Restore a backup

1. Under the profile list, select **Restore backup…**. Choose the `.rimrim` file.
2. Read the question. Change the name of the new profile if you want.
3. Select **Restore**.

![Restore a backup](images/restore-dialog.png)

The new profile appears in the list and is selected. The question and the line at the bottom also tell you about anything that the app could not restore (see [[Backup reference]]).

Restore stops while RimWorld runs, and while another long task runs.

## Share a backup

A backup holds other people's mods. The app shows this note before every backup and every restore:

> Check each mod's licence or ask its author before you share this backup.

A backup that holds game files holds RimWorld's own files. The app shows this note too:

> This backup holds RimWorld's game files. Do not share it.

## Open a backup from your file manager

Double-click a `.rimrim` file. The app opens with the question from **Restore backup…** on the screen. If the app is already open, the file opens in that window. The double-click needs set-up on some systems: see [[Backup reference]].

See also [[Backup reference]], [[Profiles]], [[Game versions]], [[Install]] and, for developers, [[Backup files]].
