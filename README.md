# KeyGlow Studio

Make keys light up when you press them, or let music drive the colours and brightness. KeyGlow Studio runs in the Windows tray and remembers your lighting settings.

**[Download KeyGlow Studio for Windows 11 x64](https://github.com/azaanO9/KeyGlow-Studio/releases/latest/download/KeyGlow-Studio-Setup.exe)** · [Release notes and SHA-256](https://github.com/azaanO9/KeyGlow-Studio/releases/latest)

## Will it work with my keyboard?

The keyboard needs to accept live lighting commands from your PC. Per-key RGB on the box alone does not guarantee compatibility. If you use a different brand, check Windows Dynamic Lighting and [OpenRGB's device list](https://openrgb.org/devices.html) for your exact model.

| Choose under **Keyboard** | How to connect |
| --- | --- |
| **Automatic** | Tries the Cosmic Byte Phantom TKL over USB first, then Windows Dynamic Lighting. Select OpenRGB manually if you use it. |
| **Phantom TKL · USB** | Connect the Cosmic Byte Phantom TKL by USB. The manufacturer's software is only needed for its profile tools. |
| **Windows Dynamic Lighting** | Check **Settings → Personalisation → Dynamic Lighting** in Windows. Enable Dynamic Lighting and allow foreground apps to control it. In KeyGlow select **Activate lighting** when offered. Keep the lighting window in focus while using this connection. |
| **OpenRGB** | Install [OpenRGB](https://openrgb.org/), confirm it detects your keyboard and supports a live mode such as Direct. Start its [SDK server](https://openrgb.org/sdk.html) locally on port **6742**. Leave it running and select **OpenRGB** in KeyGlow. |

The preview uses an 82-key layout. Per-key effects need individual LED control. Zone lighting gives a simpler result. A fixed backlight or a keyboard that only changes colour through onboard shortcuts cannot display these effects. You can still use volume shortcuts.

## Install and test in a minute

1. Download **KeyGlow-Studio-Setup.exe** using the link above. The installer includes the runtime. You do not need Node.js or a development environment.
2. Open setup. Choose **Run at startup** if you want lighting to start automatically when you sign in. The desktop shortcut is optional.
3. Click **Install**, then **Finish** with **Open KeyGlow Studio** checked. You can also open it from the Start menu.
4. Select your connection under **Keyboard**. Check the status beside the dropdown. If lighting is paused, click **Start on keyboard**.
5. For a quick test, turn **Spotify Auto** off, choose **White reactive**, then click **Start on keyboard**. Press a few keys. Each should briefly change colour and fade back.
6. For music, choose **Music sync**, start playback and click **Start on keyboard** if shown. Try **Centre to edges** for beat ripples or **Audio Spectrum** for a frequency display.

This release is unsigned. Windows may show an unknown-publisher warning. Check the download against the SHA-256 on the release page before running it. In PowerShell, from the download folder, run `Get-FileHash .\KeyGlow-Studio-Setup.exe -Algorithm SHA256`. If the values differ, do not run the file.

![KeyGlow Studio showing the Aurora effect, an RGB keyboard and music controls](editor.png)
*The editor with simulated music and keyboard data.*

## Choose how the lights react

- **Spotify Auto** is on by default. It uses music sync for audio from the Spotify desktop app and switches to white reactive after about 1.6 seconds of silence. Podcasts and ads also count as playback. For the Spotify web player, games or other apps, turn Auto off and start **Music sync** manually.
- **White reactive** lets you change the background and pressed-key colours, brightness, hold time and fade. Switch **Key reactions** off for a steady light.
- **Music sync** follows vocals and pitch by default. Start and peak brightness default to **50%** and **100%**. Adjust sensitivity, colour fade, beat intensity, light trail, palette, key reactions and what happens during silence.
- **Customise** lets you edit either effect. With Auto on, the tabs choose which settings you are editing. Spotify decides which effect is playing. **Save as** keeps a named profile in this browser on this PC.

The 13 music effects are Centre to edges, Edges to centre, Left to right, Right to left, Audio Spectrum, Immersion, Beat Box, Waterfall, Aurora, Collision, Waveform, Wave and Per key.

## Volume and brightness

Without a supported dial, open **Shortcuts** and leave **Custom controls** enabled. Standard volume keys still work.

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + ↑ or ↓ | Raise or lower Windows volume |
| Ctrl + Alt + 0 on the number row | Mute or unmute speakers |
| Ctrl + Alt + Page Up or Page Down | Change background or peak brightness by five percentage points |

With the supported Phantom TKL dial, open **Knob** to change the defaults. Turn for Windows volume, hold Shift while turning for brightness, or hold Ctrl while turning for Spotify volume. A single press plays or pauses, a double press skips forward and a triple press goes back. Alt + press mutes speakers. Ctrl + press toggles the default microphone. Select **Save controls** to apply changes.

## Startup and troubleshooting

- **Close the editor** to leave the controller running. Right-click the KeyGlow Studio tray icon to open the editor, change **Run at startup**, pause lighting or exit. Windows Dynamic Lighting still needs its foreground lighting window.
- **No lights?** Make sure the keyboard status shows a connection. Close competing RGB controllers, keeping the SDK server open if using OpenRGB. Check that lighting is running and brightness is above zero.
- **Quiet or missed beats?** Check your default Windows playback device, especially after connecting headphones. Try raising **Sensitivity**. For system audio, turn off Spotify Auto and start Music sync.
- **Shortcut unavailable?** Another app may already use it. Open **Shortcuts** to check for conflicts. Turn off **Custom controls** and save to release KeyGlow's bindings.
- **Update or uninstall** by first exiting from the tray and closing any companion panel. Run the new installer to update, or go to **Settings → Apps → Installed apps → KeyGlow Studio → Uninstall**. Local preferences and saved designs may remain.

Audio analysis and key-state checks happen locally. KeyGlow does not save audio or typed text. The editor communicates with a local controller at `127.0.0.1:47321`.

---

Made by Azaan · [GitHub](https://github.com/azaanO9)
