<div align="center">

<img src="assets/synk-hero.jpg" alt="Synk — Minimalist Mobile-to-PC Gamepad" width="100%" />

# Synk

**Turn your Android phone into a low-latency, hardware-level PC gamepad.**

*Built for PC games & Switch PC recompilations — zero ads, zero clutter, Wi-Fi + True USB mode.*

**[Download Page](https://mukundharul.github.io/Synk-Releases/)** &bull; **[Latest Release (`v1.0.0-beta`)](https://github.com/MukundhArul/Synk-Releases/releases/latest)** &bull; **[Privacy Policy](https://mukundharul.github.io/Synk-Releases/privacy.html)**

</div>

---

## Downloads (`v1.0.0-beta` — Free Open Beta)

| Platform | File | Requirements |
| :--- | :--- | :--- |
| **Windows PC Host** | [`Synk-Windows-x64.exe`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Windows-x64.exe) | Windows 10 / 11 (x64) + [ViGEmBus Driver](https://github.com/nefarius/ViGEmBus/releases/latest) |
| **Android Client (64-bit, 8 MB)** | [`Synk-Android-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-beta.apk) | Android 8.0+ (most modern phones) |
| **Android Client (Universal, 23 MB)** | [`Synk-Android-universal-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-universal-beta.apk) | Older 32-bit Android devices |

> **Open Beta Note:** All features are unlocked with zero ads and zero session timers during the Open Beta so you can play freely and share feedback!

---

## Preview

<table>
  <tr>
    <td width="68%" align="center">
      <img src="assets/gamepad-preview.jpg" alt="Synk Landscape Gamepad" width="100%" />
      <br />
      <sub><b>Landscape Gamepad</b> — Switch/Xbox layout, 1-tap Gyro, Right-Half Camera Drag, &amp; Drag-and-Drop Editor</sub>
    </td>
    <td width="32%" align="center">
      <img src="assets/connect-screen.png" alt="Synk Android Connect Screen" width="100%" />
      <br />
      <sub><b>Connect Screen</b> — QR scan, Wi-Fi auto-discovery, &amp; USB Mode</sub>
    </td>
  </tr>
</table>

---

## Why Synk?

- **Up to 8-Player Local Co-op (`ViGEmBus`):** Connect up to 8 phones at the same time (`P1–P8`) with real driver-level Xbox 360 virtual controllers, live latency badges (`ms` / `USB`), custom synced player names, analog sticks, triggers, and independent rumble feedback—even in elevated Admin games (XInput for P1–P4; DirectInput/HID/SDL2 up to P8).
- **Designed for 3D Platformers (e.g., *Super Mario Odyssey*):**
  - **Right-Half Camera Drag:** Swipe any empty space on the right half of your screen to turn the camera smoothly without hunting for the Right Stick.
  - **Slide-Across Face Buttons:** Roll your thumb directly from `Y → B` in one fluid motion without lifting off the glass.
  - **Gyro Camera Assist:** 1-tap `GYRO` toggle on the top bar with sensitivity and vertical invert options.
- **Drag-and-Drop Layout Editor & Profiles:** Switch between **Default** and **3D Platformer** presets or create custom per-game layouts by dragging and resizing any of the 16 controls.
- **1-Tap Switch / Xbox Toggle:** Swap between Switch (`B/A/Y/X`, `ZL/L/R/ZR`, `−/+`) and Xbox labels instantly, with an optional `A↔B` / `X↔Y` output swap.
- **Wi-Fi + True USB-Only Mode:** Pair in 1 second via QR code on Wi-Fi, or play over a USB cable (`127.0.0.1`) with zero Wi-Fi required.
- **400ms Safety Watchdog:** If Wi-Fi drops, a call arrives, or a cable disconnects, the PC host resets all axes and buttons within 400ms so your character never keeps running off a cliff.

---

## Quick Start Guide

### 1. Setup Windows PC
1. Download [`Synk-Windows-x64.exe`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Windows-x64.exe) and open it.
   - *If Windows SmartScreen shows "Windows protected your PC", click **More info → Run anyway**.*
2. If you don't have the ViGEmBus driver installed yet, Synk will show a **Download ViGEmBus** button—install it once and click **Re-check Driver**.
3. Click **Allow Firewall** at the bottom of the Synk window so your phone can connect on local Wi-Fi.

### 2. Setup Android Phone
1. Download and install [`Synk-Android-beta.apk`](https://github.com/MukundhArul/Synk-Releases/releases/latest/download/Synk-Android-beta.apk).
2. Open **Synk**, tap **Scan PC QR Code**, and point at the QR code on your PC screen (or pick your PC under **Nearby PCs on Wi-Fi** and enter the 6-digit PIN).
3. To verify inputs anytime in Windows: press `Win + R`, run `joy.cpl`, and test the virtual **Controller (XBOX 360 For Windows)**.

### 3. Playing Over USB Cable (No Wi-Fi Needed)
1. Enable **USB Debugging** in Android Developer Options and plug in your phone via a data USB cable.
2. Wait ~2 seconds for Synk on PC to show **USB Ready** (or click **USB Mode**).
3. On your phone, open **Manual IP or USB Cable**, tap **USB (127.0.0.1)**, enter the 6-digit PIN, and connect.
   - *If you unplug and re-plug the cable later, Synk on PC automatically re-arms the USB bridge within ~2 seconds—just tap **Reconnect** on your phone.*

---

## Troubleshooting

- **Phone can't connect over Wi-Fi:**
  - Make sure both your PC and phone are connected to the **same Wi-Fi network** (not a Guest network with client isolation).
  - Click **Allow Firewall** in Synk on PC (opens TCP `55150` and UDP `55151–55152` on all network profiles).
  - If you run a VPN (Radmin, WireGuard, Tailscale), check the **Network Address** dropdown on PC to ensure your Wi-Fi IP (`192.168.x.x`) is selected.
- **Wrong A/B or X/Y button behavior in-game:**
  - Tap the **Settings gear** at the top-center of the gamepad and toggle **Swap A↔B & X↔Y Output**.
- **Game doesn't detect Player 1:**
  - Unplug any other physical or virtual controllers (vJoy, etc.) before launching the game, or verify `P1` is shown in the Synk header.

---

## Privacy & Feedback

- **Zero Telemetry:** Synk sends zero analytics, crash reports, or input data outside your local Wi-Fi / USB connection. See our [Privacy Policy](https://mukundharul.github.io/Synk-Releases/privacy.html).
- **Bug Reports & Feature Requests:** Open an issue in this repository or reach out at `mukundharul@gmail.com`.
