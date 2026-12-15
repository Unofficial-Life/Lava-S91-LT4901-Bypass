<div align="center">

# 📱 Lava S91 (LT4901)

### Setup, Customization & Advanced Guide

*A focused guide for reset, Safe Mode setup, app control and optional bootloader access.*

<br>

[Beginner Method](Beginner%20Method.md) •
[Advanced Method](Advanced%20method.md) •
[Custom ROM & GSI](About%20Custom%20ROM.md) •
[**My Rooted Setup**](Rooted%20Setup%20Showcase.md)

<br>

![Device](https://img.shields.io/badge/Device-Lava%20S91-2563eb?style=for-the-badge&logo=android&logoColor=white)
![Android](https://img.shields.io/badge/Android-15-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Status](https://img.shields.io/badge/Status-Tested-22c55e?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ec4899?style=for-the-badge)
[![Telegram: Join the Lava S91 community](https://img.shields.io/badge/Telegram-Join%20the%20community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Lava_S91)

</div>

---

## ✨ Featured Showcase

<div align="center">

<table width="100%">
  <tr>
    <td width="50%" align="center"><a href="Rooted%20Setup%20Showcase.md"><img src="Screenshots/LS.jpg" width="150" alt="Customized Lava S91 lock screen"></a></td>
    <td width="50%" align="center"><a href="Rooted%20Setup%20Showcase.md"><img src="Screenshots/HS.jpg" width="150" alt="Customized Lava S91 home screen"></a></td>
  </tr>
</table>

<br>

**Unlocked, rooted and customized — see the [full Lava S91 setup showcase](Rooted%20Setup%20Showcase.md).**

</div>

---

## Overview

The Lava S91 (LT4901) is an Android 15 tablet distributed through the Uttar Pradesh Government's **Swami Vivekananda Yuva Sashaktikaran Yojana** program.

| Specification | Details |
| :--- | :--- |
| Display | 8.68-inch HD+ |
| Processor | MediaTek MT8786 |
| Memory | 4 GB RAM |
| Storage | 64 GB |
| Battery | 5100 mAh |
| Firmware build | `LAVA_LT4901_SW_V_V10_HW_V1.0_20261024` |
| Custom build version | `alps-mp-v0mp-V13.114_P11` |

Government-distributed devices may include **Mobile Device Management (MDM)** restrictions that affect application installation or removal, factory reset, system settings, personalization and device administration. Restrictions vary according to the policies enrolled on the device.

---

## Choose a Guide

| Guide | What it covers | Requirements |
| :--- | :--- | :--- |
| [**Beginner Method**](Beginner%20Method.md) | Factory reset, Safe Mode setup, Play Store control, Aurora Store and wallpaper customization | Tablet and Wi-Fi |
| [**Advanced Method**](Advanced%20method.md) | Bootloader unlock and root with Magisk, KernelSU or APatch | Beginner Method Step 5, PC, USB cable and Android Platform Tools |
| [**Custom ROM & GSI**](About%20Custom%20ROM.md) | Device-specific ROM status and experimental GSI information | Compatible GSI, bootloader access and recovery preparation |

> 💬 Need help or have a question ? Join the community:
>
> [![Telegram: Join the Lava S91 community](https://img.shields.io/badge/Telegram-Join%20the%20Lava%20S91%20community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Lava_S91)

> [!IMPORTANT]
> The beginner method disables Google Play Store access in **Step 4**. Aurora Store is used as an alternative app source in **Step 7**.

> [!NOTE]
> The advanced and custom-ROM paths are optional. The beginner setup is sufficient for the normal Safe Mode and Aurora Store workflow.

---

## Setup Flow

```mermaid
flowchart LR
    A([🔄 Factory Reset]) --> B([🛡️ Safe Mode])
    B --> C([🚀 Initial Setup])
    C --> D([📴 Disable Play Store])
    D --> E([⚙️ Developer Options])
    E --> F([🔁 Restart])
    F --> G([📦 Aurora Store])
    G --> H([🖼️ Wallpaper])
    E -.optional.-> R([🛠️ Bootloader & Root])
    R -.optional.-> C([💿 Custom ROM / GSI])
```

| Step | Action | Result |
| :---: | :--- | :--- |
| **1** | [Factory reset](Beginner%20Method.md#1--factory-reset) | Erases local data and restores recovery defaults |
| **2** | [Enter Safe Mode](Beginner%20Method.md#2-️-boot-into-safe-mode) | Starts Android with third-party apps disabled |
| **3** | [Complete initial setup](Beginner%20Method.md#3--initial-android-setup-safe-mode) | Configures Android while Wi-Fi is active |
| **4** | [Disable Play Store](Beginner%20Method.md#4--disable-google-play-store) | Removes Play Store access |
| **5** | [Enable developer options](Beginner%20Method.md#5-️-enable-developer-options--usb-debugging-advanced-method-required) | Prepares ADB and USB debugging |
| **6** | [Restart normally](Beginner%20Method.md#6--restart-the-tablet) | Exits Safe Mode |
| **7** | [Install Aurora Store](Beginner%20Method.md#7--install-aurora-store) | Provides an alternative app source |
| **8** | [Change wallpaper](Beginner%20Method.md#8-️-change-the-wallpaper-optional) | Personalizes the device |
| **9** | [Unlock and root](Advanced%20method.md) | Enables bootloader, Magisk, KernelSU or APatch |
| **10** | [Explore GSI options](About%20Custom%20ROM.md) | Researches experimental custom-system alternatives |

---

## Before You Begin

> [!WARNING]
> These instructions were tested on **one** Lava S91 tablet. Results may vary by firmware, Android build and device configuration.

- Back up all important local data.
- Only modify devices you own or are authorized to administer.
- Do not bypass management policies on a school, workplace or government-issued device without permission.
- Verify each step on-screen; firmware menus may use different names or order.

---

## Important Disclaimers

<details>
<summary><b>Data loss and factory reset protection</b></summary>
<br>

A factory reset permanently erases locally stored data and may trigger Factory Reset Protection (FRP). You may need the previously associated Google account to complete setup.

Unlocking the bootloader performs another factory reset.

</details>

<details>
<summary><b>Google Play Store and Google Play Services</b></summary>
<br>

Disabling the Play Store does not remove Google Play Services or organizational device management. It also does not guarantee that apps cannot be installed through other methods.

</details>

<details>
<summary><b>Aurora Store limitations</b></summary>
<br>

Aurora Store cannot replace every Play Store feature. Paid applications, Google-dependent applications, licensed purchases and account-based services may not work as expected.

</details>

<details>
<summary><b>Bootloader unlock and root risks</b></summary>
<br>

Unlocking or rooting may void the warranty, trip Play Integrity or banking-app checks, reduce device security and risk a bootloop or brick. A second factory reset is required.

</details>

<details>
<summary><b>Custom ROM and GSI risks</b></summary>
<br>

The GSI information in this repository is experimental and unverified. No dedicated Lava S91 custom ROM is known to be publicly available. Hardware features may not work, and recovery firmware may be unavailable.

</details>

<details>
<summary><b>No warranty</b></summary>
<br>

These guides are provided for educational purposes. Firmware updates and manufacturer changes may affect the steps. No procedure is guaranteed to work on every device or firmware build.

</details>

---

<div align="center">

⭐ *If this guide helped you, consider giving the repository a star.* ⭐

</div>
