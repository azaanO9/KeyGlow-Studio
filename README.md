# KeyGlow Studio

Make keys light up when you press them, or let music drive the colours and brightness. KeyGlow Studio runs in the Windows tray and remembers your lighting settings.

**[Download KeyGlow Studio for Windows 11 x64](https://github.com/azaanO9/KeyGlow-Studio/releases/latest/download/KeyGlow-Studio-Setup.exe)** · [Release notes and SHA-256](https://github.com/azaanO9/KeyGlow-Studio/releases/latest)

**Using a Cosmic Byte Firefly CB-GK-18 or CB-GK-16?** [Run the Firefly check](#firefly-tkl-test). Firmware 2.04 also has [Music cues](#firefly-music-cues).

## Finding a compatible connection

Plug in the keyboard. In the Midnight Black editor, click the keyboard name at the top left and leave **Connection** on **Automatic**. KeyGlow checks for compatible devices while the tray is running, including after reconnecting. Open **Keyboard setup** to see which interfaces Windows can detect. Detection by itself does not guarantee that a keyboard accepts live colour updates. Start with **Automatic** for music and typing effects. If you have a Firefly or Trinity, also see [saved profiles](#firefly-and-trinity-saved-profiles).

Per-key RGB means a keyboard can display individual colours. For continuous per-key music sync, the keyboard also needs a live lighting connection. Check [OpenRGB](https://openrgb.org/devices.html) and [SignalRGB](https://signalrgb.com/devices/) for your exact model.

| Choose under **Connection** | How to connect |
| --- | --- |
| **Automatic** | Uses the first available connection in this order — Phantom TKL USB, active Windows Dynamic Lighting, a local OpenRGB SDK server, an active KeyGlow effect in SignalRGB, then Chroma for a detected Razer keyboard. A manual selection stays selected until you switch back. |
| **Phantom TKL · USB** | Connect the Cosmic Byte Phantom TKL by USB. The manufacturer's software is only needed for its profile tools. |
| **Windows Dynamic Lighting** | Check **Settings → Personalisation → Dynamic Lighting** in Windows. Enable Dynamic Lighting and allow foreground apps to control it. In KeyGlow select **Activate lighting** when offered. Keep the lighting window in focus while using this connection. |
| **OpenRGB** | Install [OpenRGB](https://openrgb.org/), confirm it detects your keyboard and supports a live mode such as Direct. Start its [SDK server](https://openrgb.org/sdk.html) locally on port **6742**. Leave it running and select **OpenRGB** in KeyGlow. |
| **SignalRGB** | Select **SignalRGB effect** during setup. Restart SignalRGB, choose **KeyGlow Studio** under Installed effects, then allow a few seconds for detection. Choose SignalRGB manually if the [active effect check](https://docs.signalrgb.com/developer/signalrgb-api/lighting/) is unavailable or needs [SignalRGB Pro](https://docs.signalrgb.com/developer/signalrgb-api/introduction/). Centre the keyboard in your layout. Set the effect’s keyboard layout, width, height and ISO option to match. The effect can also change other devices on the same canvas. |
| **Razer Chroma** | Start Razer Synapse and the Razer Chroma App. Enable Chroma Apps and allow KeyGlow Studio, then connect your Razer keyboard. If its model is not recognised, select **Razer Chroma** in the editor. |

**App linked** means SignalRGB or Chroma is accepting commands. Verify that the physical keyboard lights up. If SignalRGB does not show the effect, copy `KeyGlow-SignalRGB.html` from `%LOCALAPPDATA%\Programs\KeyGlow Studio` to `Documents\WhirlwindFX\Effects` and restart SignalRGB. [SignalRGB effect locations](https://docs.signalrgb.com/guides/installation-setup/file-locations/) · [Chroma SDK](https://assets.razerzone.com/dev_portal/REST/html/index.html)

The live preview uses an 82-key layout. A mint dot beside the keyboard name means a lighting connection is active. Blue means USB detected with no active live lighting connection. Amber means KeyGlow is looking for live RGB. Grey indicates preview mode. On compatible keyboards, KeyGlow maps individual physical keys and can drive additional navigation and number pad LEDs. Some layouts and lighting zones approximate the pattern. A fixed backlight or a keyboard that only changes colour through onboard shortcuts cannot display these effects. You can still use volume shortcuts.

## Install and test in a minute

1. Download **KeyGlow-Studio-Setup.exe** using the link above. The installer includes the runtime. You do not need Node.js or a development environment.
2. Open setup. Choose **Run at startup** if you want lighting to start automatically when you sign in. The desktop shortcut is optional.
3. Click **Install**, then **Finish** with **Open KeyGlow Studio** checked. You can also open it from the Start menu.
4. Click the keyboard name above the preview. Leave **Connection** on **Automatic**. A supported keyboard can start as soon as its connection is ready. If you see **Activate lighting**, use it and keep the Windows lighting window focused. Click the power icon beside **Music sync** to resume paused lighting.
5. Open the speaker menu beside **Customise** and choose **All media**. Pause your audio, then press a few keys. Each key should change colour and fade back. Play a song or video to see Music sync start. Pause again and watch White reactive return.
6. Click **Music sync** and choose a tile under **Music effects**. Try **Centre out** for beat ripples or **Spectrum** for a frequency display. Use the side arrows to browse all 13 effects.

This release is unsigned. Windows may show an unknown-publisher warning. Check the download against the SHA-256 on the release page before running it. In PowerShell, from the download folder, run `Get-FileHash .\KeyGlow-Studio-Setup.exe -Algorithm SHA256`. If the values differ, do not run the file.

![KeyGlow Studio showing the Aurora effect, an RGB keyboard and music controls](editor.png)
*The editor with simulated music and keyboard data.*

## Firefly TKL test

Use **KeyGlow Studio 1.2.5 or later** on the PC with the keyboard attached. In an earlier 1.2 version, click the gear icon and choose **Updates → Update and restart**.

1. Connect the Firefly directly by USB. Exit the Cosmic Byte lighting utility and other RGB controllers, including their tray icons.
2. Open KeyGlow Studio and click the keyboard name at the top left, then **Keyboard setup → Scan again**. If Windows reports a generic product name, KeyGlow checks for all five USB interfaces of the wired Firefly TKL. The CB-GK-18 and CB-GK-16 share an entry.
3. Choose **Check lighting** beside **Firefly TKL**. KeyGlow reads the firmware version and brightness. On firmware 2.04 it checks the active effect and looks for an editable per-key design in up to five User Define slots. This step makes no changes. A reply through the secondary status interface (FF02) can show brightness even if the editing controls are unavailable.
4. Open **USB details → Copy USB details**. Share that text along with the model number printed underneath the keyboard if you need help. The report includes interface numbers and the check result, if available. It excludes serial numbers, Windows paths and typed keys. Nothing is sent automatically.

### Firefly Music cues

**Experimental on firmware 2.04.** Music cues listen to playback and switch between Wave and Swirl on occasional strong beats. KeyGlow chooses the speed from the spacing of recent beats and brightness from the music within your selected range. The keyboard keeps running the chosen effect between changes. The indicator in the app follows individual beats.

1. Close other RGB apps. Open **Music sync** on a detected Firefly or go to **Keyboard setup → Check lighting → Music cues**. If another keyboard already has a live connection, use the second route.
2. Choose **Spotify only** for the desktop Spotify app or **All media** for Windows playback. Play a song with a clear beat. The meter uses playback audio from the selected source and does not record the microphone.
3. Choose a limit of 1, 3, 5 or 8 changes. Tick the box, click **Start music cues** and leave the setup window open. This pauses other KeyGlow lighting. KeyGlow waits for several distinct beats before the first change.
4. Check the **Beats**, **Effect** and **Saved** counters. Once the countdown finishes, KeyGlow waits for another strong beat. The session ends when it reaches its save limit or four minutes, whichever comes first. Click **Stop** or close the setup window to end it early. The keyboard keeps the last effect.
5. If the lights do not change, select **Done → USB details → Copy USB details** before scanning again. The result includes the source, beat count and confirmed changes. A silent meter means KeyGlow is waiting for playback.

**Why do changes have a countdown?** The [CB-GK-18 hardware report](https://github.com/Varsity16/usb-hid-rgb-clock#limitations-and-warnings) found that lighting changes survived unplugging. Sending continuous updates could wear out onboard memory. KeyGlow spaces saves at least 15 seconds apart and allows up to ten per hour across effects, cues and per-key designs. The Wave and Swirl effects have been reported working on a CB-GK-18. The automatic cues were tested using synthetic playback and simulated USB.

<details>
<summary>See the Music cues panel</summary>

![KeyGlow Studio Music cues with simulated audio and a Firefly TKL](music-cues.png)

</details>

### Try a built-in effect on firmware 2.04

**Experimental.** KeyGlow checks the USB layout and asks for the current lighting settings twice. Once both replies agree, you can try an effect that runs on the keyboard. Wave and Swirl have been reported working on a CB-GK-18 running firmware 2.04. Other effects, the automatic refresh and per-key saves still need physical verification.

1. Click **Keyboard effects** beside the Firefly after **Check lighting**. If you only want to check the connection, stop here.
2. Choose **Wave** and **Colour cycle**, or **Reactive** to see a key light up when pressed. Set the brightness and speed. If Wave is already active, choose a different effect. Some modes use their own colours.
3. Check the label on your keyboard, tick the confirmation box and click **Apply once**. This pauses live lighting and saves the effect on your keyboard. KeyGlow sends no picture data for this action.
4. After a confirmed save, KeyGlow checks the active effect again automatically. Leave **Keyboard effects** open, pick another effect, tick the box and click **Apply once** when the countdown ends. You only need to click **Check lighting** again if the refresh fails or the session expires. A countdown never saves changes on its own.
5. Look at the physical keys. If an effect is missing, copy **USB details** before rescanning. If KeyGlow could not confirm the result, check the keyboard before trying again.

**If Picture 1 is empty**, KeyGlow checks Picture 5, then Pictures 2, 3 and 4. It stops at the first recognisable, non-empty design that reads back consistently. A failed transfer or unstable read stops the check. **Edit profile** names the exact picture that applying a new design would replace. Check the number before confirming. See the [saved profile instructions](#firefly-and-trinity-saved-profiles).

If all five are empty and you want per-key colours, use the [Cosmic Byte utility](https://www.thecosmicbyte.com/downloads/firefly-tkl/) to light one key in a spare **User Define** slot and save it. Exit the utility completely, then run **Check lighting** again. A recognised layout is still required. You can keep using built-in effects independently.

<details>
<summary>See the built-in effect controls</summary>

![Firefly TKL keyboard effects in KeyGlow Studio, with simulated device data](effects.png)

</details>

**No Check lighting button?** A possible match means Windows sees a USB device but KeyGlow cannot verify a single supported lighting interface. Do not apply a profile. If the board appears generic, compare the details before and after unplugging and reconnecting it. Scan again each time.

**Why can I see my typing but not RGB?** Windows key events drive the on-screen preview. Physical lighting requires a separate interface. The direct connection can check settings, save compatible static colours and select built-in effects on eligible firmware. The built-in Reactive and Ripple effects run on the keyboard. Software-driven reactions and continuous per-key music sync need a compatible streaming controller. The [CB-GK-18 hardware report](https://github.com/Varsity16/usb-hid-rgb-clock#limitations-and-warnings) describes colours surviving a power cycle, so KeyGlow avoids continuously rewriting them.

## Firefly and Trinity saved profiles

**Experimental, tested with simulated USB devices only.** These profiles let you paint an 87-key design and apply it once on compatible wired revisions. They cannot drive music sync or reactive typing directly. The commands save settings to onboard memory, which is unsuitable for constant animation updates.

| Model | Direct support in this release |
| --- | --- |
| Firefly CB-GK-16 and CB-GK-18 | Picture 1 on matching 1.04 or 2.02 firmware with colour readback. On 2.04, built-in effects and per-key editing have separate checks. The editor can use a verified Picture 1–5. |
| Trinity CB-GK-38 wired | Custom lighting profile on matching wired devices with a recognised 87-key matrix. |
| Firefly CB-GK-34, Trinity CB-GK-39 wireless and other variants | No verified direct support. Try a live connection only if it supports your exact model. |

1. Check the model printed under your keyboard. Connect by USB, close other lighting software and save a copy of any existing design you want to keep using the manufacturer's app.
2. Click the keyboard name and open **Keyboard setup → Scan again**. On a Firefly, choose **Check lighting** first. If **Edit profile** appears, check the model in the editor against the label. A partial USB match or multiple matching interfaces can prevent profile writes.
3. Pick a brush colour and click individual keys. **Use editor colours** copies the main editor’s painted colours. Nothing is sent as you paint.
4. Review the overwrite notice. Tick the confirmation box and select **Apply once**. This pauses live lighting and replaces the indicated profile on the keyboard. Do not unplug during the transfer. Scan again before another change.

KeyGlow limits saves to ten per hour, at least 15 seconds apart. The limit covers built-in effects, music cues and per-key designs. If verification fails after a transfer begins, check the keyboard before attempting any more changes. The previous profile may already have changed.

<details>
<summary>See the 87-key editor</summary>

![KeyGlow onboard profile editor with simulated Firefly data](profile-editor.png)

*Example with simulated firmware and brightness readings.*

</details>

The profile support uses public community documentation for [Firefly lighting](https://github.com/iwtga/cb-gk-16-firefly/blob/main/PROTOCOL.md#lighting), [Firefly firmware variants](https://github.com/Codebro786/cosmic-byte-gk16-firefly-fix#protocol-for-developers--openrgb) and [Trinity lighting](https://github.com/OVERxPOWERED/CBGK-Trinity-Software-linux-/blob/main/cbgk/protocol.py). See Cosmic Byte’s [Firefly](https://www.thecosmicbyte.com/downloads/firefly-tkl/) and [Trinity](https://www.thecosmicbyte.com/downloads/trinity/) pages for manufacturer software.

## Choose how the lights react

| Audio choice | What triggers Music sync |
| --- | --- |
| **All media** | Audible playback on your default Windows output. This includes browsers, video players, games, Spotify and system sounds. This is the default on a new installation. |
| **Spotify only** | Only audio from the Spotify desktop app, including podcasts and ads. Other apps and the web player do not trigger it. |
| **Manual** | You choose White reactive or Music sync yourself and start lighting when ready. |

In either automatic mode the keyboard returns to White reactive after about 1.6 seconds of silence. If several apps use the same output, All media follows their combined audio. Existing installations keep the saved audio choice.

- **White reactive** lets you change the background and pressed-key colours, brightness, hold time and fade. Switch **Key reactions** off for a steady light.
- **Music sync** follows vocals and pitch by default. Start and peak brightness default to **50%** and **100%**. Adjust sensitivity, colour fade, beat intensity, light trail, palette, key reactions and what happens during silence.
- **Customise** lets you edit either effect. In an automatic mode, these tabs choose what you are editing. Playback decides which effect is running. **Save as** keeps a named profile in this browser on this PC.

Open **Settings** (the gear in the top right) to select a saved profile, undo a change, open the per-key colour editor or check for updates. Press **Ctrl + Z** to undo a lighting edit. Click **Done** to collapse the customisation panel.

The 13 music effects are Centre out, Centre in, Left to right, Right to left, Spectrum, Immersion, Beat Box, Waterfall, Aurora, Collision, Waveform, Wave and Per key.

## Volume and brightness

The slider beside the sun adjusts the selected mode’s brightness. In **Music sync** it sets the peak, down to the start level. In **White reactive** it sets the background, up to the pressed-key level. Use **Customise** to change both limits.

Without a supported dial, open **Shortcuts** and leave **Custom controls** enabled. Standard volume keys still work.

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + ↑ or ↓ | Raise or lower Windows volume |
| Ctrl + Alt + 0 on the number row | Mute or unmute speakers |
| Ctrl + Alt + Page Up or Page Down | Change background or peak brightness by five percentage points |

With the supported Phantom TKL dial, open **Shortcuts** or click the round dial in the preview to change the defaults. Turn for Windows volume, hold Shift while turning for brightness, or hold Ctrl while turning for Spotify volume. A single press plays or pauses, a double press skips forward and a triple press goes back. Alt + press mutes speakers. Ctrl + press toggles the default microphone. Select **Save controls** to apply changes.

## One-click updates

**Coming from 1.0 or 1.1?** Exit the app from the tray and install 1.2 or later once using the download link above. Those earlier versions do not have an update checker.

The installed app checks GitHub a few seconds after starting and every six hours while running. You can also click **Settings → Updates** in the editor or **Check for updates** in the tray. Choose **Later** to defer a prompt for a day.

When an update appears, click **Update and restart** once. KeyGlow verifies signed release information and the installer’s size and SHA-256 before starting setup. Lighting pauses while setup runs. The tray starts again and the open editor refreshes. Saved profiles, audio choice and the startup preference stay in place. Windows security prompts may still appear. If the app cannot verify a download, it keeps the current version.

## Startup and troubleshooting

- **Close the editor** to leave the controller running. Right-click the KeyGlow Studio tray icon to open the editor, change **Run at startup**, pause lighting or exit. Windows Dynamic Lighting still needs its foreground lighting window.
- **No lights?** Make sure the keyboard status shows a connection. Close competing RGB controllers, keeping your selected lighting app running. Open **Keyboard setup** for any reason OpenRGB skipped a device. Check that lighting is running and brightness is above zero.
- **Quiet or missed beats?** Check your default Windows playback device, especially after connecting headphones. Try raising **Sensitivity**. For system audio, choose **All media**.
- **Shortcut unavailable?** Another app may already use it. Open **Shortcuts** to check for conflicts. Turn off **Custom controls** and save to release KeyGlow's bindings.
- **Update or uninstall** by first exiting from the tray and closing any companion panel. Run the new installer to update, or go to **Settings → Apps → Installed apps → KeyGlow Studio → Uninstall**. Local preferences and saved designs may remain.

Audio analysis and key-state checks happen locally. KeyGlow does not save audio or typed text. Update checks contact GitHub for release files. Keyboard detection runs locally. The editor communicates with a local controller at `127.0.0.1:47321`.

---

Made by Azaan · [GitHub](https://github.com/azaanO9)
