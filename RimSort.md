# RimSort

[RimSort](https://github.com/RimSort/RimSort) can show your profiles as its own instances. RimSort then sorts the profile's mods and starts the game through this app.

1. Open RimSort once, so it makes its settings file. Then close it.
2. In this app, select the profile.
3. Select **Add to RimSort**.
4. The first time, the app asks before it changes RimSort's settings file. Select **Allow**.

![Allow RimSort changes](images/consent-rimsort.png)

The app makes a backup of RimSort's settings file first. It only changes the file when RimSort is closed.

If you move the app, RimSort points to the old place. The profile's Health section then shows **Add to RimSort again**. See [[Health and mod list]].

## RimWorld 1.7

RimSort can start a RimWorld 1.7 profile only if your RimSort version supports 1.7. RimSort 1.15.0 and older cannot start any 1.7 game. RimSort then says that it cannot validate the RimWorld executable. The fix is in [RimSort#2521](https://github.com/RimSort/RimSort/pull/2521). Use a RimSort version newer than 1.15.0. <!-- SPEC.md:59; SPEC.md:127 -->
