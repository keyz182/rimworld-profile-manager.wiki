# Profiles

The list on the left shows your profiles. Select a profile to see it on the right.

![The main window with a LIVE profile](images/main-live.png)

Each profile shows how it treats its mods:

| Icon | Mode | What it does |
|---|---|---|
| House | Default | The game as it is without this app. |
| Cloud | LIVE | Uses your Steam Workshop mods. Mod updates reach this profile. |
| Snowflake | OFFLINE | Uses private copies of its mods. Workshop updates do not change them. |

Select **Play** to start the selected profile.

**Game version** shows which RimWorld the profile starts: the Steam install, or a stored version. Select **Change…** to choose. See [[Game versions]].

Under the list, **Restore backup…** makes a new profile from a `.rimrim` backup file. See [[Backups]].

> [!WARNING]
> RimWorld 1.7 clears a profile's mod list the first time the profile starts on 1.7. Keep separate profiles for 1.6 and 1.7. See [[RimWorld 1.7]].

## Make a new profile

1. Select **New profile**.
2. Type a name.
3. In **Start from**, choose the profile to copy settings from, or **Empty (no settings)**.
4. Select **OK**.

![Name the new profile](images/name-dialog.png)

When you start from a profile, you can choose what to copy:

- **Mod list**: which mods are turned on, and their order.
- **Game settings and key bindings**.
- **Mod settings**.
- **Your scenarios, ideoligions and xenotypes**.
- **Mod data**: caches, logs and replays. This is off by default.

Saves are never copied. To copy a profile with its saves, use **More → Copy profile…**.

## Copy settings into a profile

To give an existing profile the settings of another profile:

1. Select the profile, then **More → Copy settings from…**.
2. Choose the profile to copy from and what to copy.
3. Select **Copy settings**.

![Copy settings](images/copy-settings.png)

Files with the same name are replaced. The old files go to the recycle bin. You cannot copy settings into Default.

## Freeze mods (make a profile OFFLINE)

1. Select a LIVE profile.
2. Select **Freeze mods (OFFLINE)**.
3. Check the number of mods and the free space, then select **Freeze mods**.

![Freeze this profile's mods](images/freeze-dialog.png)

The app copies each turned-on mod into the profile. A large mod list can take some minutes. The bar at the bottom shows the progress.

![Freezing mods](images/busy.png)

An OFFLINE profile has two more buttons:

- **Update frozen mods**: copy the newest Workshop versions into the profile.
- **Use Steam mods (LIVE)**: use the Workshop mods again. The frozen copies stay, so you can switch back.

![An OFFLINE profile](images/main-offline.png)

## Mods that are not frozen

When you play an OFFLINE profile that has turned-on mods without a frozen copy, the app asks what to do.

![Some turned-on mods are not frozen](images/guard-dialog.png)

- **Add to profile**: freeze those mods too, then play.
- **Turn off**: turn those mods off in this profile, then play.
- **Play anyway**: play with the Workshop versions of those mods this time.
- **Cancel**: do not play.

## More menu

Select **More** for the other actions on the selected profile.

![The More menu](images/more-menu.png)

| Item | What it does |
|---|---|
| Copy profile… | Makes a new profile with the same saves, settings and mods. |
| Rename… | Changes the profile's name. |
| Open saves folder | Opens the profile's saves in your file manager. |
| Copy settings from… | See [Copy settings into a profile](#copy-settings-into-a-profile). |
| Open log | Opens the log of the last game. On RimWorld 1.7 the log is in the profile's `Logs` folder. |
| Copy log for support | Copies versions and recent log lines, to paste into a bug report. |
| Back up… | OFFLINE profiles only. Saves the profile in one `.rimrim` file. See [[Backups]]. |
| Share as modpack… | Saves the mod list and what you tick in one `.rimpack` file. See [[Modpacks]]. |
| Remove subscriptions from the pack | Only on a profile that a modpack subscribed you for. Unsubscribes from exactly those mods. See [[Modpacks]]. |
| Remove from game folder | Windows only. Removes the loader file (`winhttp.dll`) from the RimWorld folder. OFFLINE profiles on RimWorld 1.6 then cannot start until you install it again. RimWorld 1.7 does not use this file. |
| Delete… | Sends the profile to the recycle bin. You can get it back from there. |

![Delete a profile](images/confirm-delete.png)

## Find a profile

Type in **Search profiles** (or press **Ctrl+F**) to show only the profiles with that text in their name.

![Search profiles](images/search.png)
