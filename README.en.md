<p align="center">
  <img src="assets/naruline-icon.png" width="120" height="120" alt="Naruline app icon">
</p>

<h1 align="center">Naruline</h1>

<p align="center">
  <strong>Make and answer Android or iPhone calls right from your Mac—without picking up your phone.</strong><br>
  Connect an off-the-shelf <code>ESP32-WROOM-32</code> development board (Naruboard) over USB to talk through your Mac's microphone and speakers with no external servers,<br>
  and optionally record calls locally on your Mac as 2-channel stereo files (M4A, ALAC, or WAV; the other person's voice on the left and yours on the right).
</p>

<p align="center">
  <strong><a href="https://github.com/MKtalk/Naruline/releases/latest">Download for Mac</a></strong>
  · <a href="https://github.com/MKtalk/Naruline/releases">Release Notes</a>
  · <a href="https://naruline.app/help/">Help Center (Korean)</a>
  · <a href="https://naruline.app/en/">Official Website</a>
  · <a href="README.md">한국어</a>
</p>

<p align="center">
  <img src="assets/naruline-app.png" width="860" alt="Naruline for Mac main window showing USB device connection, Naruboard and smartphone connection status, always-on 3×4 dial keypad, caller info, audio status, and recent recordings"><br>
  <sub><em>Korean UI shown; English UI can be selected anytime in Settings → General → Language.</em></sub>
</p>

<p align="center">
  <a href="#how-it-works">How It Works</a> ·
  <a href="#key-features">Key Features</a> ·
  <a href="#requirements-and-naruboard-buying-guide">Requirements &amp; Board Guide</a> ·
  <a href="#from-installation-to-your-first-call">Setup Guide</a> ·
  <a href="#app-and-firmware-updates">Updates</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#privacy-and-important-notices">Privacy &amp; Notices</a> ·
  <a href="#license-scope-of-use-and-support">License &amp; Support</a>
</p>

> [!NOTE]
> Check the latest version, minimum supported macOS version, and SHA-256 checksum on the [Latest GitHub Release](https://github.com/MKtalk/Naruline/releases/latest), and download the official DMG (`Naruline-v*.dmg`) from **Assets**. *(The auto-generated `Source code` archives are not macOS installers. See [GitHub Releases](https://github.com/MKtalk/Naruline/releases) for all versions and changelogs.)*

---

## How It Works

macOS does not natively act as a Bluetooth Hands-Free Profile (HFP) receiver for smartphones—leaving Android (Galaxy) users with no built-in Mac calling bridge. Naruline uses an off-the-shelf `ESP32-WROOM-32` development board (**BYOD**, Bring Your Own Device) as a local USB bridge between your phone and Mac.

```mermaid
flowchart LR
  Mac["Mac<br/>Naruline App · 100% Local<br/>Mic · Speakers · Opt-in M4A/ALAC/WAV Recording"]
  Board["Naruboard<br/>ESP32-WROOM-32<br/>In-App Signed Firmware"]
  Phone["Smartphone<br/>Android (Galaxy) · iPhone<br/>Standard Bluetooth HFP · PBAP"]

  Mac <-->|"USB · 921.6kbps<br/>Digital Audio · Call Control"| Board
  Board <-->|"Bluetooth HFP · PBAP<br/>6-Digit Numeric Comparison"| Phone
```

- **100% Local Digital Audio**: Call audio streams digitally to your Mac over USB—no analog re-recording and no cloud relay servers.
- **No Developer Tools Needed**: You do not need ESP-IDF or Python. Naruline for Mac flashes and updates signed official firmware directly over USB inside the app.

---

## Key Features

### Call Control and Caller ID
- **Always-On 3×4 Dial Keypad & Quick Dialing**: Type or paste phone numbers on your Mac, press `Return` to dial, or click external `tel:` links. Pasting and `tel:` links sanitize hyphens (`-`), spaces, and parentheses into the dial field and never auto-dial without confirmation.
- **Caller Number, Contact Lookup & Call Timer**: Displays the caller's number and matching smartphone contact name during incoming and active calls, plus an elapsed call timer (`MM:SS` / `HH:MM:SS`) in the header and menu bar. Uses single-number lookup (PBAP) for the active call without syncing your full address book.
- **In-Call Keypad (DTMF)**: Send `0–9`, `*`, and `#` tones for automated phone menus (IVR) using either the on-screen keypad or your Mac's physical keyboard.

### Mac Audio Devices and Speaker Echo Cancellation (AEC)
- **Use Your Existing Mac Audio Setup**: Talk in real-time 8/16kHz (wideband mSBC / CVSD) duplex audio with your macOS default input and output devices—wired earphones, external condenser mics, USB audio interfaces, or built-in mic and speakers.
- **Speaker Echo Cancellation (AEC)**: Enabled by default to reduce echo from the other person's voice returning into your microphone during speakerphone calls. Bluetooth headsets such as AirPods keep their built-in processing. *(Configurable in **Settings → General → Call Audio**; changes take effect on the next call.)*
- **Quick Audio Switcher & Microphone Level Meter**: Quickly switch macOS input and output devices from the in-app audio card and monitor input signal with a live microphone level meter. If your audio device changes or microphone input stalls, Naruline attempts automatic recovery and provides a **Retry Audio** button when needed.
- **Instant Mute**: Mute your outgoing voice immediately from the app.

### Background Mode (Dock & Menu Bar), Floating Incoming Banner, and Quit Protection
- **Stay Ready Even When the Window Is Closed**: Closing the main window (`X` / `⌘W`) keeps Naruline running in the Dock and menu bar, preserving your USB link, active call, and recording. Clicking the Dock icon reopens the existing window without duplicates.
- **Menu Bar Quick Controls and Dock Badges**: Check connection, incoming call, active call, recording, and firmware status at a glance via the menu bar icon and Dock badges (`REC`, `!`), and quickly run **Answer Call**, **End Call**, **Mute**, or **Start/Stop Call Recording** from the menu bar.
- **Floating Incoming Banner, Notification Actions & Opt-In Shortcuts**: When a call arrives while the window is closed or in the background, Naruline shows a compact non-activating floating banner (caller info, Answer, Decline, Open Main Window) instead of forcing the full window forward. Local notifications omit caller numbers and contact names while adding Answer/Decline actions, and optional global shortcuts (`⌃⌥⌘A` Answer / `⌃⌥⌘D` Decline, off by default) can be enabled in **Settings → General**.
- **Accidental Quit Protection and Call Preservation**: Pressing `⌘Q` during an active call, recording, or firmware flash shows a confirmation dialog. Disconnecting in the app or unplugging USB never forcefully drops an active call on your smartphone.

### Local 2-Channel Stereo Recording (M4A · ALAC · WAV, Optional)
- **Off by Default with Explicit Confirmation**: Auto-Recording is disabled by default. After choosing a local folder, every time you switch it on you must review the notice-and-consent prompt (reminding you to inform the other party and obtain consent) and click **Turn On Auto-Recording**. Changes take effect on the next call.
- **Current-Call Manual Recording**: Start or stop recording for the current call only via **Start Recording** / **Stop Recording** (or the menu bar) without changing your Auto-Recording preference. Each manual start shows a confirmation prompt, and incoming ringtone audio is excluded.
- **Selectable Formats & Split Channels (No Lock-in)**: Saves the other person's voice (RX) on the Left channel (L) and your voice sent from Naruboard to your phone (TX monitor) on the Right channel (R). Choose **Standard M4A** (AAC-LC 64 kbps @ 16 kHz / 48 kbps @ 8 kHz, default, ~28 MB/hr at 16 kHz), **Compact M4A** (AAC-LC 32 kbps, ~14 MB/hr), **Lossless M4A (ALAC)** (~115 MB/hr), or **Lossless WAV (Raw PCM)** (~230 MB/hr)—open, use, or delete directly in Finder with no proprietary lock-in.
- **Crash-Safe Conversion, WAV Fallback & Recovery**: Writes to an owner-only (`0600`) temporary WAV file (`pcm-<UUID>.wav`) during the call. For M4A/ALAC, Naruline transcodes in the background after the call ends to an owner-only (`0600`) temporary file (`transcode-<UUID>.m4a`), verifies it, publishes `ContactName_PhoneNumber_Timestamp.m4a`, and removes the temporary WAV (preserving the original WAV intact on conversion failure, low disk space, quit, or sleep). After an unexpected quit, the next launch attempts recovery of eligible temporary WAV files and cleans up leftover `transcode-*.m4a` files.
- **Automatic Session List Cleanup**: Check format badges and conversion/WAV-fallback status in **Recent Recordings**, and click **Reveal in Finder** to locate files. Quitting the app clears the on-screen recent list while keeping your M4A/WAV files in your recording folder.

### Secure Bluetooth Pairing, Opt-In Auto-Reconnect, Built-In Firmware Flasher, and Bilingual UI
- **Mac-Initiated 1:1 Secure Pairing**: Naruboard stays non-discoverable during normal operation. It becomes discoverable under a unique name (`Naruboard-XXXX`) only for a limited window after you click **Settings → Naruboard → Pair New Smartphone**. Both Galaxy (Android) and iPhone require verifying the **6-digit code** on both screens and manually approving.
- **Opt-In Auto-Reconnect Last Verified Naruboard**: Enable **Auto-Reconnect Last Verified Naruboard** (off by default) in **Settings → Naruboard** to make a single reconnect attempt on launch, wake, or USB replug only for the last verified compatible USB-UART port. Never retries infinitely or reconnects after manual disconnect or during firmware updates.
- **In-App Signed Firmware Flashing and USB Device Filtering**: Verifies Ed25519 signatures before flashing or updating official firmware directly inside the app, and never locks BYOD boards with eFuse, Secure Boot, or Flash Encryption. Only compatible USB-UART bridges appear as candidates; smartphones and unsupported `ESP32-S2/S3/C3/C6` boards are blocked before flashing.
- **Korean / English Bilingual UI**: Switch the display language immediately between `한국어` and `English` in **Settings → General → Language**.

---

## Requirements and Naruboard Buying Guide

| Item | Supported Environment | Notes |
| --- | --- | --- |
| **Mac** | Apple Silicon Mac (M1 or later), **macOS 13 (Ventura) or later** | Check the [Latest GitHub Release](https://github.com/MKtalk/Naruline/releases/latest) for each release's minimum macOS version |
| **Smartphone** | **Android (Galaxy, Pixel, etc.)** or **iPhone (iOS)** | Any smartphone supporting standard Bluetooth Hands-Free Profile (HFP) calling |
| **Naruboard** | **ESP32-WROOM-32** series dev board with Classic Bluetooth | Buy off-the-shelf from electronics shops or marketplaces (BYOD, ~$5–$10) |
| **USB Cable** | **Data-capable** USB cable matching the board's port | Charge-only cables will not work; connect directly to your Mac if a hub is unstable |

### Naruboard (ESP32) Buying Checklist

| Spec | Details |
| --- | --- |
| **Recommended Model** | `ESP32-WROOM-32E` |
| **Compatible Models** | `ESP32-WROOM-32D`, `ESP32-WROOM-32` |
| **Pin Count · Flash** | Any pin count (30-pin, 38-pin, etc.) / 4MB+ flash (4MB, 8MB, and 16MB supported) |
| **USB-UART Bridge** | **CP2102 (CP210x)** recommended for best stability *(CH340/CH341/CH9102/CH343, FTDI, PL2303, MCP2200/2221, and Exar bridges are also supported)* |
| **Unsupported Boards** | `ESP32-S2`, `ESP32-S3`, `ESP32-C3`, `ESP32-C6`, `ESP32-H2`, and other **boards without Classic Bluetooth** *(such as BLE-only or native-USB models)* |

For more details, see [What You Need](https://naruline.app/en/#buy) on the official website or [First-Time Setup — Prepare Hardware (Korean)](https://naruline.app/help/start/#prepare).

---

## From Installation to Your First Call

### 1. Download and Install the Mac App
1. Open the [Latest GitHub Release](https://github.com/MKtalk/Naruline/releases/latest), check the version, minimum supported macOS version, and SHA-256 checksum, and download the official DMG from **Assets**.
2. Open the downloaded DMG, drag **Naruline** into your **Applications** folder, and launch it from there. *(Do not launch the app directly from inside the DMG.)*

### 2. Install Firmware on Naruboard
1. Connect your Naruboard to your Mac with a data-capable USB cable.
2. In Naruline, open **Settings** (`⌘,`) → **Naruboard**, and select your board's port under **USB Port**. *(Initially shown as a port name such as `usbserial`.)*
3. Click **Install Firmware** and confirm the target device in the dialog. Initial installation overwrites the board's existing firmware and settings and takes about 1 minute. Do not unplug the USB cable until it completes.
4. If the board does not enter flashing mode automatically, follow the on-screen prompt to hold the board's **BOOT** button and try again.
5. Once it reconnects, check **Current Version**. If it does not reconnect automatically, select the port in the main sidebar and click **Connect Device**. *(If Naruline firmware is already installed on the board, simply click **Connect Device**.)*

### 3. Pair Your Smartphone via Bluetooth
1. Click **Settings → Naruboard → Pair New Smartphone**, and note the **Bluetooth Name** (`Naruboard-XXXX`) shown in the Mac app.
2. Open **Settings → Bluetooth** on your smartphone and select the matching `Naruboard-XXXX` device.
3. Verify that the **6-digit code** matches on both your smartphone and the Mac app, accept on your phone, and click **Approve** in Naruline. *(If the codes do not match, click **Reject** and cancel immediately.)*
4. Confirm in the sidebar under **Connection Status** that both **Naruboard** (firmware version) and **Smartphone** (device name) show green indicators.

> [!TIP]
> Naruboard registers **one** smartphone at a time. To switch phones, run **Pair New Smartphone** again—completing a new pairing replaces the previous one. To clear pairing keys stored on the board, click **Settings → Naruboard → Unpair**.

### 4. Configure Audio and Make Your First Call
1. In macOS **System Settings → Sound**, select the input (microphone) and output (speakers or earphones) devices you want to use for calls.
2. Enter a number on the app's keypad and click **Call**. When a call comes in, click **Answer** in the window header or **Answer Call** in the menu bar.
3. If prompted for microphone access, click **Allow Microphone** and press the call button again.
4. During a call, enter IVR digits with the on-screen keypad or your Mac keyboard, click **Mute** to silence your microphone, and click **End Call** to hang up.

### 5. Set Up Auto-Recording (Optional)
1. Before turning on recording, inform the other party, confirm their consent, and check applicable call-recording laws.
2. Open **Settings** (`⌘,`) → **General** → **Call Recording**, click **Choose Folder…** to pick a local Mac folder for recordings, and pick your **Recording Format** (default: **Standard M4A**). *(To keep files strictly local, choose a folder that is not synced to a cloud drive.)*
3. Turn on the **Auto-Recording** switch that appears after selecting a folder, read the confirmation prompt, and click **Turn On Auto-Recording**. *(Changes take effect on the next call. You can also record just the current call via **Start Recording**.)*
4. During a call, check the **Recording** badge in the header and the `REC` badge on the Dock icon. After the call ends, click **Reveal in Finder** under **Recent Recordings** to verify the saved file (M4A, ALAC, WAV, or fallback WAV if conversion did not complete).

<details>
<summary><strong>Settings Preview (Settings → Naruboard / Settings → General)</strong></summary>

<br>

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="assets/naruline-settings-naruboard.png" width="420" alt="Naruline Settings Naruboard tab showing USB port, Bluetooth name, paired smartphone, and firmware install and update"><br>
      <sub><strong>Settings → Naruboard</strong> · USB port, Bluetooth pairing, firmware install &amp; update (Korean UI shown)</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <img src="assets/naruline-settings-general.png" width="420" alt="Naruline Settings General tab showing display language, call recording and folder, and Speaker Echo Cancellation (AEC)"><br>
      <sub><strong>Settings → General</strong> · Display language, Auto-Recording &amp; folder, Speaker Echo Cancellation (AEC) (Korean UI shown)</sub>
    </td>
  </tr>
</table>

</details>

For additional details, see the [Setup Overview](https://naruline.app/en/#setup) on the official website or the detailed guides in Korean: [First-Time Setup](https://naruline.app/help/start/) · [Call Audio Guide](https://naruline.app/help/audio/) · [Auto-Recording & Finding Files](https://naruline.app/help/recording/).

---

## App and Firmware Updates

The Mac app and Naruboard firmware have separate versions and are updated independently only after your approval. Finish any active calls, recordings, and background recording conversions before updating.

- **Mac App Updates**: Choose **Naruline → Check for Updates…** in the menu bar and follow the prompts (uses Sparkle 2; silent auto-install is disabled, and restarts are deferred during active calls, recording, background conversion, pairing, or firmware flashing). You can also update manually by downloading the latest DMG from the [Latest GitHub Release](https://github.com/MKtalk/Naruline/releases/latest), quitting Naruline, and replacing the app in your **Applications** folder.
- **Naruboard Firmware Updates**: Connect your board, open **Settings → Naruboard**, compare **Current Version** with **Bundled Version**, and click **Firmware Update** (then click **Update** in the confirmation dialog).

For more details, see [GitHub Releases](https://github.com/MKtalk/Naruline/releases) and the [App & Firmware Updates Guide (Korean)](https://naruline.app/help/updates/).

---

## Troubleshooting

<details>
<summary><strong>USB device does not appear in the list or the board does not respond</strong></summary>

1. Switch to a verified data-capable USB cable and, if possible, bypass USB hubs and connect directly to your Mac.
2. Click the refresh button next to **USB Device** in the sidebar, and quit any other serial monitor apps holding the port.
3. Smartphones and boards without Classic Bluetooth (`ESP32-S2`, `S3`, `C3`, `C6`, etc.) are excluded from Naruboard candidates.
4. For a brand-new board, install firmware first in **Settings → Naruboard**.

Learn more: [USB Connection Troubleshooting (Korean)](https://naruline.app/help/usb/)

</details>

<details>
<summary><strong>Naruboard does not appear in my smartphone's Bluetooth list</strong></summary>

1. First check that a firmware version appears under **Connection Status → Naruboard** in the sidebar.
2. Naruboard stays hidden by default. Click **Settings → Naruboard → Pair New Smartphone** to open discovery mode, then look for `Naruboard-XXXX` in your smartphone's **Settings → Bluetooth**.
3. If stale pairing data prevents reconnection, forget the existing Naruboard entry on your phone, click **Settings → Naruboard → Unpair** in Naruline, and pair again from scratch.

Learn more: [Bluetooth Pairing Troubleshooting (Korean)](https://naruline.app/help/bluetooth/)

</details>

<details>
<summary><strong>One-way audio or echo through speakers</strong></summary>

- **The other person cannot hear you**: Check that **Mute** is not active in Naruline, verify Naruline is allowed in macOS **System Settings → Privacy & Security → Microphone**, and check your **Sound → Input** device.
- **You cannot hear the other person**: Check your macOS **System Settings → Sound → Output** device and volume, and make sure your smartphone's active call audio output is routed to Naruboard.
- **Echo when using speakers**: Check that **Speaker Echo Cancellation (AEC)** is turned on in **Settings → General → Call Audio**. *(Changes take effect on the next call.)*
- **Audio suddenly stopped**: Click **Retry Audio** if it appears in the app.

Learn more: [Call Audio Troubleshooting (Korean)](https://naruline.app/help/audio/#one-way)

</details>

<details>
<summary><strong>Recording file is missing or only partially saved</strong></summary>

1. Verify that **Auto-Recording** was enabled **before** the call began, or that you clicked **Start Recording** during the call. Settings changes apply starting with the next call.
2. Check the folder path shown in **Settings → General → Call Recording → Recording Folder** in Finder. If you changed folders recently, check the previous folder as well.
3. If an M4A/ALAC conversion is still running, wait until it finishes. On conversion failure, quit, or sleep, the original `.wav` file is preserved as a fallback.
4. If folder write permissions or free disk space (at least 50MB recommended) are insufficient, choose a writable folder with enough space. Unplugging USB mid-call may result in a partial recording.

Learn more: [Recording Settings & Finding Files (Korean)](https://naruline.app/help/recording/#missing-file)

</details>

<details>
<summary><strong>Firmware installation or update fails</strong></summary>

1. If multiple USB devices are connected, double-check the selected port and confirm the board is an `ESP32-WROOM-32` series model.
2. If the board does not enter flashing mode automatically, hold the board's **BOOT** button and try again.
3. If writing finishes but the version does not appear immediately, wait for reconnection verification to finish, or reconnect USB after the operation ends and click **Connect Device**.

Learn more: [Firmware Installation Failure Troubleshooting (Korean)](https://naruline.app/help/updates/#firmware-failure)

</details>

You can also check the [FAQ on the Official Website](https://naruline.app/en/#faq), or browse the full [Naruline Help Center (Korean)](https://naruline.app/help/) and [Detailed FAQ (Korean)](https://naruline.app/help/faq/).

---

## Privacy and Important Notices

- **100% Local Processing**: No account sign-up is required. Naruline does not upload call audio, caller numbers, single-number contact lookups, or recorded files (M4A, ALAC, WAV) to any external server, and app diagnostic logs exclude phone numbers, contact names, DTMF digits, pairing codes, and audio.
- **Limited Internet Usage**: The app only uses HTTPS when checking for updates (`appcast.xml`)—manually or when you opt in to automatic checks—and downloading app updates. Anonymous system profiling and silent auto-install are disabled.
- **Emergency Calls**: Calling relies on your smartphone and mobile network. **Always place emergency calls (such as 911, 112, or 119) directly on your smartphone.**
- **Call Recording Legal Compliance**: Auto-Recording is off by default. Before enabling recording, check all applicable call-recording laws for both you and the other party (including one-party and all-party consent laws) as well as organizational rules, provide all required notices, and obtain all required consents.

See the [Privacy Policy](https://naruline.app/en/privacy/) for full details.

---

## License, Scope of Use, and Support

- **Worldwide Personal-Use Free License and Local Law Compliance**: Core call control and 2-channel stereo local recording (M4A, ALAC, and WAV) are free **worldwide solely for individual personal use**. Naruline is developed and provided based on the standards of the Republic of Korea, and you are responsible for complying with all applicable laws of your place of residence and the other party's location (including call-recording, radio, telecommunications, and export control regulations).
- **Business, Organization, Institution, or Non-Personal Use**: Contact [support@naruline.app](mailto:support@naruline.app) before use.
- **Software License and Third-Party Open Source**: The Naruline app and its firmware are proprietary software. Copyright notices and corresponding source downloads for third-party open-source components (such as Sparkle, `esptool`/`espefuse` GPL-3.0 corresponding source, and ESP-IDF v6.1) are available on the [Third-Party Licenses](https://naruline.app/en/licenses/) page and inside the app bundle (`Contents/Resources/ThirdPartyLicenses/`). *(In the event of any discrepancy between the Korean and English legal terms, the Korean version prevails.)*
- **What to Include When Reporting an Issue**: Please share your macOS version, Naruline app version (**Naruline → About Naruline**), Naruboard firmware version and board model, smartphone model, the step where the issue occurred, and any error message. *(Blur or mask phone numbers, contact names, and 6-digit pairing codes in screenshots, and do not attach call recording files.)*

[Official Website](https://naruline.app/en/) · [License & Terms of Use](https://naruline.app/en/terms/) · [Privacy Policy](https://naruline.app/en/privacy/) · [Third-Party Licenses](https://naruline.app/en/licenses/) · [Contact (support@naruline.app)](mailto:support@naruline.app)
