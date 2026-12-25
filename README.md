# Moto Z2 Play (`albus`) — Gamepads, HID & USB-Ethernet Kernel

<div align="center">

![Android](https://img.shields.io/badge/Android-11-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kernel](https://img.shields.io/badge/Linux-3.18.140-FCC624?style=flat-square&logo=linux&logoColor=black)
![LineageOS](https://img.shields.io/badge/LineageOS-18.1-167C80?style=flat-square&logo=lineageos&logoColor=white)
![Build](https://img.shields.io/github/actions/workflow/status/shekanya23/android_kernel_motorola_msm8953/build.yml?branch=lineage-18.1&style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/shekanya23/android_kernel_motorola_msm8953/lineage-18.1?style=flat-square)
![Release](https://img.shields.io/github/v/release/shekanya23/android_kernel_motorola_msm8953?style=flat-square&color=blue)
![Downloads](https://img.shields.io/github/downloads/shekanya23/android_kernel_motorola_msm8953/total?style=flat-square&color=brightgreen)
![Stars](https://img.shields.io/github/stars/shekanya23/android_kernel_motorola_msm8953?style=flat-square&color=yellow)
![License](https://img.shields.io/github/license/shekanya23/android_kernel_motorola_msm8953?style=flat-square)

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/f1xlf)

</div>

A modified kernel and boot image built from official **LineageOS 18.1 (Android 11)** sources (`Linux 3.18.140`, compiled with the original `Android Clang 11.0.2 r383902b1` + `GCC 4.9` toolchain) for **Motorola Moto Z2 Play (`albus`)** with full out-of-the-box support for game controllers, force feedback, external HID peripherals, and USB OTG Ethernet adapters.

<div align="center">

https://github.com/user-attachments/assets/345529e0-95da-41d0-a6e8-04d7a6fb77ea

</div>

## Feature Matrix

<div align="center">

| Device / Feature | Stock LOS 18.1 | This Kernel |
| :--- | :---: | :---: |
| **Sony DualShock 3 / DualShock 4 (BT & USB)** | ❌ | ✅ |
| **DS4 Touchpad, Touchpad Click, Gyro & Blue Player LED** | ❌ | ✅ |
| **Xbox One / Xbox Series S\|X & 8BitDo (BT & USB)** | ⚠️ Partial | ✅ |
| **ASUS ROG / Nexus & Nintendo Wii Remote (`hid-wiimote`)** | ❌ | ✅ |
| **Third-Party USB Gamepads & Wheels (DragonRise, GreenAsia, Thrustmaster, Zeroplus, SmartJoy)** | ❌ | ✅ |
| **Controller Force Feedback (Rumble)** | ❌ | ✅ |
| **USB OTG / Bluetooth Mice & Keyboards** | ⚠️ Basic | ✅ |
| **Logitech Unifying / Lightspeed 2.4 GHz Dongles** | ❌ | ✅ |
| **USB OTG Ethernet Adapters (Realtek RTL8150/8152/8153, ASIX AX88179, CDC)** | ⚠️ Partial | ✅ |
| **Moto Actions, Fingerprint, Camera, Audio & Moto Mods** | ✅ | ✅ |

</div>

<details>
<summary><b>View Enabled Kernel Config Flags (<code>albus_defconfig</code>)</b></summary>

```ini
# Core Input, Joysticks, Mice & Force Feedback
CONFIG_INPUT_FF_MEMLESS=y
CONFIG_INPUT_JOYDEV=y
CONFIG_INPUT_MOUSE=y

# Sony, Xbox, Nintendo, ASUS & Third-Party Gamepads
CONFIG_HID_SONY=y
CONFIG_SONY_FF=y
CONFIG_JOYSTICK_XPAD_FF=y
CONFIG_JOYSTICK_XPAD_LEDS=y
CONFIG_HID_WIIMOTE=y
CONFIG_HID_ASUS_GAMEPAD=y
CONFIG_HID_DRAGONRISE=y
CONFIG_DRAGONRISE_FF=y
CONFIG_HID_GREENASIA=y
CONFIG_GREENASIA_FF=y
CONFIG_HID_SMARTJOYPLUS=y
CONFIG_SMARTJOYPLUS_FF=y
CONFIG_HID_THRUSTMASTER=y
CONFIG_THRUSTMASTER_FF=y
CONFIG_HID_ZEROPLUS=y
CONFIG_ZEROPLUS_FF=y

# Logitech Wireless & Realtek USB OTG Ethernet
CONFIG_HID_LOGITECH=y
CONFIG_HID_LOGITECH_DJ=y
CONFIG_HID_LOGITECH_HIDPP=y
CONFIG_USB_RTL8150=y
CONFIG_USB_RTL8152=y
```

</details>

## Known Limitations (Android 11)
> [!NOTE]
> * **Single Vibration Channel (`Vibrator0` only):** Only `Vibrator0` is exposed to apps (the kernel driver still drives both controller motors simultaneously through this channel). Independent dual-motor control (`VibratorManager` / `Vibrator1`) is an **Android 12 (API 31)+** framework feature and cannot be backported at the kernel level.
> * **USB OTG Ethernet Throughput:** Moto Z2 Play hardware operates its USB-C port at **USB 2.0 (480 Mbps)** speeds, so Gigabit USB Ethernet adapters (`RTL8153` / `AX88179`) cap at ~300–350 Mbps real-world throughput with ultra-low latency.

## Downloads & Build Provenance
Prebuilt `boot_albus_los18.1-...img` and `Image.gz-dtb_albus_los18.1-...` images are available on the **[Releases](../../releases)** page.  
Each release is published as an **Immutable Release** and includes a **`Release attestation (json)`** proving that the binaries were automatically built from this repository's source code via GitHub Actions.

## Installation
> [!WARNING]
> This boot image is intended **exclusively for LineageOS 18.1 (Android 11)** on **Motorola Moto Z2 Play (`albus`)**. Always back up your current `Boot` partition in TWRP before flashing.

1. Download the latest `boot_albus_los18.1-...img` from the **[Releases](../../releases)** page.
2. *(Optional, if using Root — APatch or Magisk)*: Patch the downloaded `boot_albus_los18.1-...img` inside the **APatch** or **Magisk** app on your device.
3. Reboot into **TWRP** → tap **Install** → tap **Install Image** → select the patched (or stock modified) `.img` file → select the **Boot** partition and swipe to flash.
4. Reboot System.
5. Enjoy!

## Updates & Discussion
Follow the Telegram channel for new builds, updates, and feedback:

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/f1xlf)

</div>

## Support & Donate
Over the entire lifecycle of the Moto Z2 Play, approximately 2 million units were sold. Of those, about 5,000 had LineageOS installed, and today, only a few hundred remain in active use. I hope this kernel helped get your controllers, HID peripherals, or USB Ethernet adapters working on your Z2 Play. If even 500 of you were to chip in $1 each, I’d be able to afford a new phone — and if at least 10 of you do, that would at least cover the cost of a pizza!

<div align="center">

[![Donate](https://img.shields.io/badge/Donate-FF6B6B?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/shekanya23/shekanya23/blob/main/DONATE.md)

</div>

## License
This project is licensed under the **GNU General Public License v2.0** — see the [LICENSE](LICENSE) file for details.

[![Star History Chart](https://api.star-history.com/svg?repos=shekanya23/android_kernel_motorola_msm8953&type=Date)](https://star-history.com/#shekanya23/android_kernel_motorola_msm8953&Date)
