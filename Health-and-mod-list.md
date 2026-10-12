# Health and mod list

## Health

The **Health** section of a profile shows problems that the app finds. Each problem has a button that fixes it. With no problems, it shows **No problems found.**

![Health](images/health.png)

| Problem | Fix |
|---|---|
| Turned-on mods would load from Steam in an OFFLINE profile. | **Freeze them** |
| Windows, RimWorld 1.6: OFFLINE needs a small loader file in the RimWorld folder. | **Install loader…** The app asks before it adds the file. |
| Windows, RimWorld 1.6: another tool's `winhttp.dll` is in the RimWorld folder. | Remove that tool's file. The app does not remove files it did not add. |
| RimSort points to an old place of this app. | **Add to RimSort again** |
| Only the game's own content is turned on, while Default has more mods. | **Copy settings from…** See [[Profiles]]. |
| Profiles also exist in another folder that this app does not use. | **Open that folder** |

RimWorld 1.7 does not need the loader file, so the health check does not look for it there. <!-- SPEC.md:193; crates/rwpm-core/src/profile/health.rs:68 -->

## Mod list

Select **View mod list** to see the profile's turned-on mods in load order. Select **Back** to return.

![Mods in a profile](images/mod-list.png)

Each mod shows where it loads from:

| Source | Meaning |
|---|---|
| Game | RimWorld itself or a DLC. |
| Frozen copy | The profile's private copy (OFFLINE). |
| Steam Workshop | Your Workshop subscription. |
| Mods folder | The game's `Mods` folder. |

A flag shows a problem with a mod: **Not installed**, **Not frozen** or **Installed twice**.

Type in **Search mods** (or press **Ctrl+F**) to find a mod in a long list.
