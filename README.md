# KeyGlow Studio

Make keys light up when you press them, or let music drive the colours and brightness. KeyGlow Studio runs in the Windows tray and remembers your lighting settings.

**[Download KeyGlow Studio for Windows 11 x64](https://github.com/azaanO9/KeyGlow-Studio/releases/latest/download/KeyGlow-Studio-Setup.exe)** · [Release notes and SHA-256](https://github.com/azaanO9/KeyGlow-Studio/releases/latest)

## Finding a compatible connection

Open **Keyboard setup → Scan again**. KeyGlow lists keyboard interfaces that Windows can see. Detection by itself does not guarantee that a keyboard accepts live colour updates. Start with **Automatic** for music and typing effects. If you have a Firefly or Trinity, also see [saved profiles](#firefly-and-trinity-saved-profiles).

Per-key RGB means a keyboard can display individual colours. For music sync, the keyboard also needs a live lighting connection. Check [OpenRGB](https://openrgb.org/devices.html) and [SignalRGB](https://signalrgb.com/devices/) for your exact model.

| Choose under **Keyboard** | How to connect |
| --- | --- |
| **Automatic** | Checks the Phantom TKL over USB, Windows Dynamic Lighting, then a running OpenRGB SDK server on this PC. You can select any connection manually. |
| **Phantom TKL · USB** | Connect the Cosmic Byte Phantom TKL by USB. The manufacturer's software is only needed for its profile tools. |
| **Windows Dynamic Lighting** | Check **Settings → Personalisation → Dynamic Lighting** in Windows. Enable Dynamic Lighting and allow foreground apps to control it. In KeyGlow select **Activate lighting** when offered. Keep the lighting window in focus while using this connection. |
| **OpenRGB** | Install [OpenRGB](https://openrgb.org/), confirm it detects your keyboard and supports a live mode such as Direct. Start its [SDK server](https://openrgb.org/sdk.html) locally on port **6742**. Leave it running and select **OpenRGB** in KeyGlow. |
| **SignalRGB** | Select **SignalRGB effect** during setup. Restart SignalRGB, choose **KeyGlow Studio** under Installed effects, then select SignalRGB in KeyGlow. Centre the keyboard in your layout. Set the effect’s keyboard layout, width, height and ISO option to match. The effect can also change other devices on the same canvas. |
| **Razer Chroma** | Start Razer Synapse and the Razer Chroma App. Enable Chroma Apps and allow KeyGlow Studio, then select **Razer Chroma** in the editor. |

**App linked** means SignalRGB or Chroma is accepting commands. Verify that the physical keyboard lights up. If SignalRGB does not show the effect, copy `KeyGlow-SignalRGB.html` from `%LOCALAPPDATA%\Programs\KeyGlow Studio` to `Documents\WhirlwindFX\Effects` and restart SignalRGB. [SignalRGB effect locations](https://docs.signalrgb.com/guides/installation-setup/file-locations/) · [Chroma SDK](https://assets.razerzone.com/dev_portal/REST/html/index.html)

The live preview uses an 82-key layout. On compatible keyboards, KeyGlow maps individual physical keys and can drive additional navigation and number pad LEDs. Some layouts and lighting zones approximate the pattern. A fixed backlight or a keyboard that only changes colour through onboard shortcuts cannot display these effects. You can still use volume shortcuts.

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

## Firefly and Trinity saved profiles

**Experimental, tested with simulated USB devices only.** These profiles let you paint an 87-key design and apply it once on compatible wired revisions. They cannot drive music sync or reactive typing directly. The commands save settings to onboard memory, which is unsuitable for constant animation updates.

| Model | Direct support in this release |
| --- | --- |
| Firefly CB-GK-16 | Picture 1 on matching USB interfaces with a supported firmware response (1.04 or 2.02). Requires successful colour readback. |
| Trinity CB-GK-38 wired | Custom lighting profile on matching wired devices with a recognised 87-key matrix. |
| Firefly CB-GK-18 / CB-GK-34, Trinity CB-GK-39 wireless and other variants | No verified direct support. Try a live connection only if it supports your exact model. |

1. Check the model printed under your keyboard. Connect by USB, close other lighting software and save a copy of any existing design you want to keep using the manufacturer's app.
2. Open **Keyboard setup → Scan again**. If **Edit profile** appears, check the model in the editor against the label. If the name is generic or several interfaces match, KeyGlow skips the device.
3. Pick a brush colour and click individual keys. **Use editor colours** copies the main editor’s painted colours. Nothing is sent as you paint.
4. Review the overwrite notice. Tick the confirmation box and select **Apply once**. This pauses live lighting and replaces the indicated profile on the keyboard. Do not unplug during the transfer. Scan again before another change.

KeyGlow limits attempts to ten per hour, at least 15 seconds apart. If verification fails after a transfer begins, check the keyboard before attempting any more changes. The previous profile may already have changed.

<details>
<summary>See the 87-key editor</summary>

![KeyGlow onboard profile editor with simulated Firefly data](profile-editor.png)

</details>

The profile support uses public community documentation for [Firefly lighting](https://github.com/iwtga/cb-gk-16-firefly/blob/main/PROTOCOL.md#lighting), [Firefly firmware variants](https://github.com/Codebro786/cosmic-byte-gk16-firefly-fix#protocol-for-developers--openrgb) and [Trinity lighting](https://github.com/OVERxPOWERED/CBGK-Trinity-Software-linux-/blob/main/cbgk/protocol.py). See Cosmic Byte’s [Firefly](https://www.thecosmicbyte.com/downloads/firefly-tkl/) and [Trinity](https://www.thecosmicbyte.com/downloads/trinity/) pages for manufacturer software.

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
- **No lights?** Make sure the keyboard status shows a connection. Close competing RGB controllers, keeping your selected lighting app running. Open **Keyboard setup** for any reason OpenRGB skipped a device. Check that lighting is running and brightness is above zero.
- **Quiet or missed beats?** Check your default Windows playback device, especially after connecting headphones. Try raising **Sensitivity**. For system audio, turn off Spotify Auto and start Music sync.
- **Shortcut unavailable?** Another app may already use it. Open **Shortcuts** to check for conflicts. Turn off **Custom controls** and save to release KeyGlow's bindings.
- **Update or uninstall** by first exiting from the tray and closing any companion panel. Run the new installer to update, or go to **Settings → Apps → Installed apps → KeyGlow Studio → Uninstall**. Local preferences and saved designs may remain.

Audio analysis and key-state checks happen locally. KeyGlow does not save audio or typed text. The editor communicates with a local controller at `127.0.0.1:47321`.

---

Made by Azaan · [GitHub](https://github.com/azaanO9)
