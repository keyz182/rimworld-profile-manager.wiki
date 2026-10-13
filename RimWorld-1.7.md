# RimWorld 1.7

RimWorld 1.7 is on Steam's `unstable` branch. It runs on a new engine, Waylith, not on Unity. <!-- SPEC.md:112 -->

The app supports 1.7 on Linux and Windows. Profiles work on 1.7 as on 1.6: LIVE, OFFLINE and Default. <!-- SPEC.md:118; SPEC.md:120; crates/rwpm/src/gui/text.rs:133-136 -->

macOS is not supported on 1.7 yet. <!-- SPEC.md:54; crates/rwpm-core/src/discovery.rs:21-22 -->

## Your mod list after the first start on 1.7

> [!WARNING]
> The first time a profile starts on 1.7, the game clears its mod list. A 1.6 mod list does not carry over to 1.7. <!-- SPEC.md:112; crates/rwpm/src/gui/text.rs:133-136 -->

- Keep separate profiles for 1.6 and 1.7.
- If you press **Play** in Steam without this app's launch options, the game starts Default. Default's mod list is then cleared too. <!-- SPEC.md:278 -->

To keep a 1.6 profile, make a new profile for 1.7 with **New profile**. See [[Profiles]].

To play 1.6 and 1.7 without a new download each time you switch, store each version. See [[Game versions]].

## What is different on 1.7

| | 1.6 | 1.7 |
|---|---|---|
| Game program | `RimWorldLinux` (Linux), `RimWorldWin64.exe` (Windows) | `RimWorld` (Linux), `RimWorld.exe` (Windows) <!-- SPEC.md:192; crates/rwpm-core/src/discovery.rs:21-26 --> |
| How OFFLINE gets its own mods | UnityDoorstop loads the payload | a .NET startup hook loads the payload <!-- SPEC.md:187 --> |
| Windows loader file (`winhttp.dll`) | needed for OFFLINE | never needed; the app does not ask for it <!-- SPEC.md:193 --> |
| Game log of a profile | `<profile>/Player.log` | `<profile>/Logs/Player.log` <!-- SPEC.md:190; crates/rwpm-core/src/profile/store.rs:87-96 --> |
| Game log of Default | `<game save dir>/Player.log` | `<game save dir>/Logs/Player.log` <!-- SPEC.md:190 --> |

The app finds the engine itself. A `Waylith.dll` file beside the game program means 1.7. <!-- SPEC.md:192; crates/rwpm-core/src/discovery.rs:35-42 -->

**More → Open log** and **More → Copy log for support** use the correct log for the game you have. <!-- SPEC.md:190 --> On 1.7 the game keeps the log of the game before as `Player-prev.log` in the same `Logs` folder. <!-- SPEC.md:116 -->

## Steam overlay on Linux

On a Linux desktop that uses Wayland, RimWorld 1.7 opens a native Wayland window. The Steam overlay (Shift+Tab) does not open in that window. This is how the game works, with or without this app. <!-- SPEC.md:58; SPEC.md:125 -->

To get the overlay:

1. In Steam, open RimWorld's **Properties → General → Launch options**.
2. Put `FORCE_X11=1` at the start of the line, followed by a space. Keep the rest of the line.
3. Start the game.

For example: `FORCE_X11=1 "<path to rwpm>" run <profile> -- %command%`

The game then runs through XWayland. With fractional display scaling, it can look less sharp. <!-- SPEC.md:58 --> On Windows, the overlay works without this setting. <!-- SPEC.md:179 -->

## In-game Restart

The in-game Restart works on 1.7. The restarted game keeps the profile's saves, settings and OFFLINE mods. <!-- SPEC.md:189; SPEC.md:120 -->

## What was tested

| Platform | Tested |
|---|---|
| Linux | OFFLINE and LIVE, started with `rwpm run`. <!-- SPEC.md:118 --> |
| Windows | OFFLINE, LIVE and in-game Restart, started from Steam's launch options. <!-- SPEC.md:120 --> |

For how the app does this inside, see [[Doorstop and the payload]] and [[RimWorld startup]].
