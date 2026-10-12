# Troubleshooting

## Messages

Errors show as a red line at the bottom of the window.

![An error message](images/error-notice.png)

### RimWorld was not found

![RimWorld not found](images/no-game.png)

Select **Find RimWorld…** and choose the RimWorld folder. You can also set it in [[Settings]].

### Steam and RimSort need this app's launcher, which could not be set up

The AppImage, or the app with Flatpak Steam, could not copy its launcher into its data folder. Check that the data folder can be written to and has free space. Then close the app and open it again. See [[Install]] for the data folder.

### Busy: other changes wait

The app does one long task at a time, for example freezing mods. The bar at the bottom shows the progress. Wait until it is done.

## The mod list is empty after I started RimWorld 1.7

This is the game, not the app. The first time a profile starts on RimWorld 1.7, the game clears its mod list. A 1.6 mod list does not carry over to 1.7. <!-- SPEC.md:112; crates/rwpm/src/gui/text.rs:133-136 -->

- Keep separate profiles for 1.6 and 1.7.
- If you pressed **Play** in Steam without this app's launch options, the game started Default. Default's mod list is then cleared too. <!-- SPEC.md:278 -->

See [[RimWorld 1.7]].

## Logs

Each profile keeps a log of its last game.

- **More → Open log** opens it.
- **More → Copy log for support** copies the app version, the game version and the last log lines. Paste them into your bug report.

Both use the log of the game version you have. <!-- SPEC.md:190 -->

| Game | Profile log | Default log |
|---|---|---|
| RimWorld 1.6 | `<profile>/Player.log` | `<game save dir>/Player.log` |
| RimWorld 1.7 | `<profile>/Logs/Player.log` | `<game save dir>/Logs/Player.log` |

<!-- crates/rwpm-core/src/profile/store.rs:82-96; SPEC.md:190 -->

On RimWorld 1.7, the log of the game before is `Player-prev.log` in the same `Logs` folder. <!-- SPEC.md:116 -->

## Remove the app

Your profiles and saves stay in the data folder until you remove it yourself. See [[Install]] for where it is.

1. If you set up Steam, clear RimWorld's **Launch options** in Steam. If you do not, Steam cannot start the game.
2. On Windows, select **More → Remove from game folder** to remove the loader file from the RimWorld folder.
3. Remove the app:
   - Windows installer: **Settings → Apps → Installed apps → RimWorld Profile Manager → Uninstall**.
   - Zip, AppImage or tar.gz: delete the file or folder. With the tar.gz, run `./install-desktop-entry.sh --remove` first.
