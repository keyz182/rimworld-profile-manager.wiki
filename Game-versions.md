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

## More

For disk use, where the versions are kept, the known limits and what was tested, see [[Game versions reference]].

See also [[RimWorld 1.7]].
