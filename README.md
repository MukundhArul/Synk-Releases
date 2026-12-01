<div align="center">

<img src="assets/synk-hero.jpg" alt="Synk — Minimalist Mobile-to-PC Gamepad" width="100%" />

# Synk

**Turn your Android phone into a low-latency, hardware-level PC gamepad.**

*Built for PC games, emulators, and Switch PC recompilations — zero ads, zero session timers, Wi-Fi + True USB mode.*

<p>
  <img src="https://img.shields.io/badge/Release-v1.0.3%20Open%20Beta-38BDF8?style=flat-square" alt="Open Beta v1.0.3" />
  <img src="https://img.shields.io/badge/Players-Up%20to%208%20(P1--P8)-4ADE80?style=flat-square" alt="Up to 8 Players" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%2B%20Android%208%2B-818CF8?style=flat-square" alt="Windows and Android" />
  <img src="https://img.shields.io/badge/Price-100%25%20Free%20%E2%80%A2%20No%20Ads-FBBF24?style=flat-square" alt="Free Open Beta" />
</p>

**[Download Page](https://mukundharul.github.io/Synk-Releases/)** &bull; **[Latest Release Assets](https://github.com/MukundhArul/Synk-Releases/releases/latest)** &bull; **[Privacy Policy](https://mukundharul.github.io/Synk-Releases/privacy.html)**

</div>

---

## Downloads (Free Open Beta)

| Platform | Download | Requirements |
| :--- | :--- | :--- |
| **Windows PC Host (`x64`)** | [`Synk-Windows-x64.exe`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Windows-x64.exe) | Windows 10 / 11 (`x64`) + [ViGEmBus Driver](https://github.com/nefarius/ViGEmBus/releases/latest) |
| **Android App (`64-bit`, 8 MB)** | [`Synk-Android-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-beta.apk) | Android `8.0+` (recommended for modern phones) |
| **Android App (`Universal`, 23 MB)** | [`Synk-Android-universal-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-universal-beta.apk) | Older 32-bit / ARMv7 Android devices |

> **Open Beta Note:** Every feature is unlocked—up to 8 players, per-player Xbox 360 / DualShock 4 modes, custom layouts, combo macros, and USB mode—with **zero ads** and **zero timers**.

---

## Preview

<table>
  <tr>
    <td width="68%" align="center">
      <img src="assets/gamepad-preview.jpg" alt="Synk Landscape Gamepad" width="100%" />
      <br />
      <sub><b>Landscape Gamepad</b> — Custom layouts, Tap-to-Hold triggers, Combo macros, 1-tap Gyro &amp; Camera Drag</sub>
    </td>
    <td width="32%" align="center">
      <img src="assets/connect-screen.png" alt="Synk Android Connect Screen" width="100%" />
      <br />
      <sub><b>Connect Screen</b> — QR scan, Wi-Fi auto-discovery, USB mode &amp; per-player mode selector</sub>
    </td>
  </tr>
</table>

---

## Why Synk?

- **Up to 8-Player Co-op (`P1–P8`):** Pair up to 8 phones at once (`P1–P4` XInput + `P1–P8` HID / DirectInput / SDL2) with live latency badges (`ms` / `USB`), synced player names, and rumble feedback.
- **Per-Player Xbox 360 or DualShock 4 + 6-Axis Motion:** Each player chooses their own virtual controller on Android or PC—use **Xbox 360** for XInput titles or **DualShock 4** with live gyro + accelerometer streaming for Ryujinx, Cemu, Dolphin, and Steam Input.
- **Built for 3D Platformers &amp; Touch Comfort:**
  - **Right-Half Camera Drag:** Swipe any empty space on the right half of your screen to pan the camera without hunting for the Right Stick.
  - **Slide-Across Face Buttons:** Roll your thumb directly across `Y → B` in one motion without lifting off the glass.
  - **Tap-to-Hold &amp; Combo Macros:** Set any trigger or button to lock ON with one tap, or create draggable multi-button combo pills (`Y+B`, `L3+R3`, etc.).
  - **Drag-and-Drop Layout Editor:** Switch between **Default** and **3D Platformer** presets or customize your own per-game layouts.
- **1-Tap Switch, Xbox &amp; PlayStation Labels:** Instant toggle between Switch (`B/A/Y/X`, `ZL/L/R/ZR`, `−/+`) and Xbox labels, optional `A↔B` / `X↔Y` swap, plus PlayStation symbols in DS4 mode.
- **Wi-Fi + True USB-Only Mode:** Pair in 1 second via QR code on Wi-Fi, or play over a USB cable (`127.0.0.1`) with zero Wi-Fi required.
- **400 ms Safety Watchdog:** If Wi-Fi drops, a call interrupts, or a USB cable unplugs, all virtual sticks and buttons automatically reset within 400 ms.

---

## Quick Start Guide

### 1. Setup Windows PC
1. Download and launch [`Synk-Windows-x64.exe`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Windows-x64.exe).
   - *If Windows SmartScreen shows "Windows protected your PC", click **More info → Run anyway**.*
2. If ViGEmBus isn't installed yet, click **Download ViGEmBus**, install it once, and click **Re-check Driver**.
3. Click **Firewall** at the bottom of the Synk window so local Wi-Fi devices can reach your PC.

### 2. Setup Android Phone
1. Install [`Synk-Android-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-beta.apk) (or the Universal APK on older 32-bit devices).
2. Choose **Xbox 360** or **DS4 + 6-Axis** at the top, set an optional **Player name**, and tap **Scan PC QR Code** (or pick your PC under **Nearby PCs on Wi-Fi** and enter the 6-digit PIN).
3. Press `Win + R` → `joy.cpl` on Windows anytime to test your virtual controller live.

### 3. Playing Over USB Cable (No Wi-Fi Needed)
1. Enable **USB Debugging** in Android Developer Options and connect with a data USB cable.
2. Wait ~2 seconds for Synk on PC to show **USB Ready** (or click **USB Mode**).
3. On Android, expand **Manual IP or USB Cable**, tap **USB (127.0.0.1)**, enter the 6-digit PIN, and connect.
   - *Unplugging and re-plugging later automatically re-arms the USB bridge within ~2 seconds.*

---

## Troubleshooting

- **Phone can't connect over Wi-Fi:**
  - Confirm both PC and phone are on the **same Wi-Fi network** (avoid Guest networks with client isolation).
  - Click **Firewall** in Synk on PC (opens TCP `55150` and UDP `55151–55152`).
  - If using a VPN (Radmin, WireGuard, Tailscale), check the **Network Address** dropdown on PC to make sure your `192.168.x.x` LAN IP is selected.
- **Wrong `A/B` or `X/Y` actions in-game:**
  - Open **Controller Settings (`⚙`)** on your phone and toggle **Swap A↔B &amp; X↔Y Output**.
- **Game doesn't detect Player 1:**
  - Disconnect unused physical or virtual controllers (`vJoy`, etc.) before launching the game and confirm your phone shows `P1`.

---

## Privacy &amp; Contact

- **Zero Telemetry:** Synk never sends analytics, crash logs, or controller inputs outside your local network or USB cable. See the [Privacy Policy](https://mukundharul.github.io/Synk-Releases/privacy.html).
- **Support &amp; Feedback:** Open an issue in this repository or email `mukundharul@gmail.com`.
