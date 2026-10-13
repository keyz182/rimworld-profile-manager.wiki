# Play from Steam

You can start a profile with Steam's own **Play** button. Steam then starts that profile, not Default.

1. In the app, select the profile, then **Set up Steam**.
2. Select **Copy line**.
3. In Steam, open your Library, right-click RimWorld and choose **Properties**.
4. On the **General** tab, paste the line into **Launch options**. Replace anything already there.
5. Start RimWorld from Steam as usual.

On Linux with a Wayland desktop, RimWorld 1.7 needs `FORCE_X11=1` at the start of the line for the Steam overlay. See [Steam overlay on Linux](RimWorld-1.7#steam-overlay-on-linux).

![Start a profile from Steam](images/steam-guide.png)

The page in the app shows when Steam started the profile. It updates by itself.

Steam starts only the profile on the line. To play another profile from Steam, paste that profile's line instead.

To play Default from Steam again, clear **Launch options** in Steam.

> **Important:** The line names the app's file. If you move or remove the app, clear the line in Steam first, or Steam cannot start RimWorld.
