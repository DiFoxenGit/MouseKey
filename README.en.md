<div align="center">

<img src="docs/banner.png" alt="MouseKey — remote access to your own computers" width="100%">

<br>

**Control a second PC and automate repetitive tasks.**

On Windows, share a screen, transfer files and build a scenario from blocks. The Android remote starts tasks prepared on the PC and shows their progress.

[Windows x64 · 0.32.0](https://github.com/DiFoxenGit/MouseKey/releases/download/v0.32.0/MouseKey_0.32.0_x64-setup.exe) · [Android remote · 0.1.3](https://github.com/DiFoxenGit/MouseKey/releases/download/v0.32.0/MouseKey_Remote_0.1.3_android.apk) · [Verify downloads](#download)

<br>

[![Download](https://img.shields.io/github/v/release/DiFoxenGit/MouseKey?label=download&color=C94B00)](https://github.com/DiFoxenGit/MouseKey/releases/latest)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?logo=windows&logoColor=white)
![Connection](https://img.shields.io/badge/connection-P2P%20WebRTC-E8672E)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20русский-7F6554)
![License](https://img.shields.io/badge/license-proprietary-241611)

[**⬇️ Download**](#download) ·
[**🖼 Screenshots**](#screenshots) ·
[**🚀 Install**](#install) ·
[**🧩 Scenarios**](docs/scenarios.en.md) ·
[**🛡 Privacy and security**](#privacy-and-security) ·
[**Русский**](README.md)

</div>

---

## Contents

- [What it is](#what-it-is)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [System requirements](#system-requirements)
- [Download](#download)
- [Install](#install)
- [Privacy and security](#privacy-and-security)
- [FAQ](#faq)
- [License](#license)
- [Scenario guide](docs/scenarios.en.md)
- [UI audit and proposals](docs/scenario-interface-audit-2026-11-17.md)

---

## What it is

Choose **Share screen** on the first PC. On the second PC, select **Connect to PC** and enter the code and password. Share these details only with someone you trust to control your PC.

For local automation, open the editor from the home screen. In 0.32.0, click the stream and press **F8** to pause a scenario after the current gesture. Press **F8** again to resume. **F12** stops the run, while **Ctrl+Space** releases remote input.

| | |
|---|---|
| 🔑 **Code and password** | Windows hosts keep a nine-digit number and password; temporary legacy codes are also supported |
| ⚡ **Direct P2P** | Video and input go straight between the computers (WebRTC); if the network blocks that, through a relay |
| 🖱 **Mouse and keyboard** | Click the stream to control; Ctrl+Space releases input. Escape is forwarded to the remote PC |
| 📋 **Clipboard and files** | A shared clipboard in both directions and file transfer during a session |
| 🖥 **Change screen** | Pick a screen or a window; Fit, 1:1, Stretch and full screen |
| 🎚 **Quality** | Sharp, Smooth and Lite profiles, quality and 30 or 60 frames per second |
| ⏸ **Pause remote control** | The partner still sees the screen, but their mouse and keyboard do not reach it; held keys are released |
| 🦊 **Tray** | Session state, End session, Pause remote control; the tray never opens access without asking |
| 🔌 **ESP32 board** | Optional: mouse and keyboard input through a board that acts as a regular USB device |
| 🧩 **Scenarios (Windows)** | ESP keys/clicks/scrolling, window focus, precise image comparisons, template search and click, OCR text variables, loops and variables, timing ranges, curved paths, connected visual blocks, account-backed layouts with reference images and clock scheduling; [guide](docs/scenarios.en.md) |
| 📚 **Reusable scenarios** | Drag top cards for linked calls or save independent snapshots below; source edits affect linked calls only; [guide](docs/reusable-scenarios.md) |
| 🗂 **Scenario library** | Top cards, search, local/account states, per-scenario upload and deletion, up to eight references and start from a selected block |
| 🗔 **Multiple instances** | Launch the app again for separate settings, scenarios and ESP connections in each instance |
| 👤 **My computers** | Accounts sync cards, validate credentials on add, show availability and connect explicitly |
| 🪟 **Windows and startup** | Screen-only windows, live snapping, numeric dimensions and opt-in automatic sharing |
| 🎨 **Fox Brand** | Toffee, Cocoa and Forest palettes, light and dark themes; English and Russian |
| 🔄 **Auto-update** | Updates are signed with the project key and checked before they install |

## Screenshots

MouseKey 0.32.0 in light and dark themes. These browser captures use the release interface and test data. Windows system controls appear only in the desktop app.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/home-light-en.png" alt="MouseKey home screen in the light theme: Share screen and Connect to a PC"></td>
<td width="50%"><img src="docs/screenshots/home-dark-en.png" alt="MouseKey home screen in the dark theme"></td>
</tr>
<tr>
<td align="center"><b>Home</b><br><sub>light theme</sub></td>
<td align="center"><b>Home</b><br><sub>dark theme</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/connect-light-en.png" alt="Connect to a computer with the partner's code and password, light theme"></td>
<td width="50%"><img src="docs/screenshots/connect-dark-en.png" alt="Connect to a computer with the partner's code and password, dark theme"></td>
</tr>
<tr>
<td align="center"><b>Connect with a code and password</b><br><sub>light theme</sub></td>
<td align="center"><b>Connect with a code and password</b><br><sub>dark theme</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/settings-light-en.png" alt="Settings: profile, quality, frame rate, priority, palette and theme, light theme"></td>
<td width="50%"><img src="docs/screenshots/settings-dark-en.png" alt="Settings in the dark theme"></td>
</tr>
<tr>
<td align="center"><b>Settings</b><br><sub>light theme</sub></td>
<td align="center"><b>Settings</b><br><sub>dark theme</sub></td>
</tr>
</table>

### Scenario designer

In the [counter example](docs/examples/graph-while.json), the first block sets a variable to zero. The loop adds one while the value is less than three. The [scenario guide](docs/scenarios.en.md) explains branching, debugging and saving.

![MouseKey 0.32.0 with the initial value, loop condition and increment](docs/images/0.32.0/editor-en.png)

### Android remote

On the PC, open **Starts and commands**, name a command entry point and connect it to the first block of the task. Enable **Phone remote** and enter the token on your phone. Keep the token private.

Remote 0.1.3 lets you start a task, check its current step and stop it. The desktop and editor stay on the PC. A dropped connection does not stop the task. Revoke access on the PC.

<img src="docs/images/0.32.0/remote-en.png" width="300" alt="Android remote showing the task, current step, iteration and stop button">

*Browser capture of the 0.1.3 WebView interface with sample tasks.*

## How it works

```mermaid
sequenceDiagram
    participant H as 🖥 Your PC (shares the screen)
    participant S as 📡 Connection server
    participant C as 💻 Partner's PC (controls)
    H->>S: Enables screen sharing
    C->>S: Requests access by code
    S->>H: Forwards the invitation after checking access
    H-->>C: Encrypted WebRTC stream
    C-->>H: Input, clipboard and files
```

The connection server helps set up the session. If a direct connection is unavailable, the encrypted stream goes through a relay. MouseKey releases held keys when the session ends.

## System requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Component** | Microsoft Edge WebView2 — already in Windows 11; on Windows 10 the installer sets it up |
| **Network** | Internet on both PCs: the connection server finds the partner by code |
| **ESP32 board** | Ordinary remote control supports software input. Configure ESP on the target PC to run scenarios |

For Linux (X11), use [release 0.3.2](https://github.com/DiFoxenGit/MouseKey/releases/tag/v0.3.2). Current 0.32.0 scenarios execute on Windows.

## Download

[Release 0.32.0](https://github.com/DiFoxenGit/MouseKey/releases/tag/v0.32.0) · [All releases](https://github.com/DiFoxenGit/MouseKey/releases)

| File | Purpose |
|---|---|
| [`MouseKey_0.32.0_x64-setup.exe`](https://github.com/DiFoxenGit/MouseKey/releases/download/v0.32.0/MouseKey_0.32.0_x64-setup.exe) | Windows 10 and 11 x64 installer |
| [`MouseKey_Remote_0.1.3_android.apk`](https://github.com/DiFoxenGit/MouseKey/releases/download/v0.32.0/MouseKey_Remote_0.1.3_android.apk) | Optional Android remote for tasks on the PC |
| [`SHA256SUMS.txt`](https://github.com/DiFoxenGit/MouseKey/releases/download/v0.32.0/SHA256SUMS.txt) | Release checksums |
| `*.sig`, `latest.json` | Installer signature and update feed for the app |
| `fds-build.json`, `release-manifest.json` | Build and verification metadata |
| `THIRD_PARTY_NOTICES.md`, `THIRD-PARTY-NOTICES-Installer.txt`, `THIRD-PARTY-NOTICES-Android.txt` | Component notices |

<details>
<summary><b>How to check a downloaded file</b></summary>

<br>

In PowerShell:

```powershell
Get-FileHash .\MouseKey_0.32.0_x64-setup.exe -Algorithm SHA256
```

The hash must match the file's line in `SHA256SUMS.txt` of the same release.

</details>

## Install

1. Download the [Windows installer](#download) and verify its checksum.
2. Run the installer and follow the steps.
3. On the PC that will be controlled, press **Share screen**, pick a screen and read out the code and password.
4. On the other PC, press **Connect to a PC**, enter the code and password, then **Connect**.

> [!NOTE]
> The application update signature and Windows publisher checks are separate. If SmartScreen shows a warning, verify the download source and checksum. Cancel the installation if the checksum differs.

Version 0.3.0 used an obsolete update address. To upgrade from that version, download the installer manually.

## Privacy and security

Account scenario saves upload workflows, linked sources, reference images and presets, with version history. These are separate account data, not part of the encrypted stream.

- **Accounts sync computer cards.** Registration uses a username and password without email or phone. The server stores password hashes, hashed session tokens and grants to saved computers.
- **You enable sharing.** Manual sharing uses the screen picker. Automatic sharing is off by default and must be enabled explicitly; it starts with the first application instance.
- **Persistent access can be revoked.** Administrator changes to a number or password invalidate saved grants. Computer passwords are not stored in accounts. Windows host secrets use Windows Credential Manager.
- **The connection server does not see the session.** It only passes the offer and the answer and does not store
  them; the screen, sound, input, clipboard and files go between the computers directly or through a relay — either
  way inside WebRTC encryption (DTLS-SRTP).
- **Pause and end take effect at once.** Pause remote control stops the partner's input, End session closes the
  connection; if the app crashes, the session closes too and held keys are released.
- **Crash details without extras.** Copy details on the crash screen removes the user name from paths and the
  parameters from addresses; nothing is sent anywhere automatically.
- **Signed updates.** The app installs an update only with the project key's signature.

Found a vulnerability? Report it privately — see [SECURITY.md](SECURITY.md).

## FAQ

<details>
<summary><b>Is the source code here?</b></summary>

<br>

No. This is a showcase: releases with installers, the changelog and feedback. MouseKey's code is closed.

</details>

<details>
<summary><b>The connection does not start</b></summary>

<br>

Check connectivity on both PCs and that the host is sharing. A red indicator means the computer is offline or busy. Add the card again after a password change. Legacy six-digit temporary codes expire after 10 minutes.

</details>

<details>
<summary><b>Can I control a PC when nobody is at it?</b></summary>

<br>

Yes. Enable startup and automatic desktop sharing on the Windows host. Automatic sharing runs in instance #1. Automatic and manual sharing use browser capture/WebRTC, requesting up to 3840×2160 at 60 fps; actual quality and audio depend on the source, hardware and network. See [persistent access](docs/access.md).

</details>

## Changes

[Historical release highlights](docs/release-highlights-archive.en.md) are archived separately: native video and hover-based input described there are not the current mode.

What is new in each version — [CHANGELOG.md](CHANGELOG.md) and the [release](https://github.com/DiFoxenGit/MouseKey/releases) notes.

## License

MouseKey is proprietary freeware, all rights reserved: you may download and use it, but not redistribute it modified
or take it apart — see [LICENSE](LICENSE). Open-source components inside the app and their licenses —
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

<div align="center"><br><sub>© 2026–2027 DiFoxen · MouseKey — your own remote access · <a href="README.md">Русский</a></sub></div>
