<div align="center">

# 📱 Lava S91 Tablet

The Lava S91 (LT4901) is an Android 15 tablet distributed by the Uttar Pradesh Government under the Swami Vivekananda Yuva Sashaktikaran Yojana. It features an 8.68-inch HD+ display, MediaTek MT8786 processor, 4GB RAM, 64GB internal storage and a 5100mAh battery.

The government-distributed variant may come with Mobile Device Management (MDM) restrictions, limiting certain functions such as application installation/uninstallation, factory reset, system settings, personalisation and device administration. The tablet may also be remotely managed by the authorised organisation. Actual restrictions depend on the management policies enrolled on the device.


### Setup & Customization Guide

*Factory reset → Safe Mode setup → Play Store off → Aurora Store → your own look.*

<br>

![Device](https://img.shields.io/badge/Device-Lava%20S91-2563eb?style=for-the-badge&logo=android&logoColor=white)
![Android](https://img.shields.io/badge/Android-Tablet-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Status](https://img.shields.io/badge/Status-Tested-22c55e?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ec4899?style=for-the-badge)

<br>

[Beginner method](Beginner%20Method.md) •
[Advanced method](Advanced%20method.md)

</div>

---

> [!IMPORTANT]
> **You will not be able to use the Google Play Store after following the beginner method.**
>
> The Play Store is disabled in the beginner method's Step 4. Use **Aurora Store** instead in Step 7, which provides access to apps from the Play catalog without requiring a Google account if you sign in anonymously.
>
> The advanced method is optional and has separate requirements and risks.

> [!WARNING]
> **Read before proceeding**
>
> These instructions were tested on **one** Lava S91 tablet. Results may vary depending on firmware and Android version. Follow these guides at your own risk.
>
> Only modify devices you own or have permission to administer. If your tablet was issued by an organization, consult its administrator before resetting or changing its configuration.

## Choose a Method

| Method | Best for | Requirements |
| :--- | :--- | :--- |
| [**Beginner Method**](Beginner%20Method.md) | A quick setup, Play Store removal, Aurora Store, and wallpaper customization | Tablet and Wi-Fi |
| [**Advanced Method**](Advanced%20method.md) | Unlocking the bootloader and installing Magisk, KernelSU, or APatch | Beginner Step 5, a PC, USB cable, and Android Platform Tools |

## ✨ What You'll Accomplish

```mermaid
flowchart LR
    A([🔄 Factory Reset]) --> B([🛡️ Safe Mode])
    B --> C([🚀 Initial Setup])
    C --> D([📴 Disable Play Store])
    D --> E([⚙️ Developer Options])
    E --> F([🔁 Restart])
    F --> G([📦 Aurora Store])
    G --> H([🖼️ Wallpaper])
    E -.optional.-> R([🛠️ Root / Advanced])
```

| Step | Task | Goal |
| :---: | :--- | :--- |
| **1** | 🔄 Factory Reset | Start from a clean slate |
| **2** | 🛡️ Boot into Safe Mode | Before the initial setup |
| **3** | 🚀 Initial Android Setup | Complete it while in Safe Mode |
| **4** | 📴 Disable Play Store | Right after Wi-Fi is turned off |
| **5** | ⚙️ Developer Options | Plus optional USB Debugging |
| **6** | 🔁 Restart | Back to normal mode |
| **7** | 📦 Install Aurora Store | Your app store alternative |
| **8** | 🖼️ Change Wallpaper | Make it yours |
| **9** | 🛠️ Advanced / Root *(optional)* | Unlock bootloader and root |

---

## ⚠️ Important Disclaimers

<details>
<summary><b>1. 🗑️ Data Loss</b></summary>
<br>

Factory resetting permanently deletes locally stored data. Always back up important files before proceeding.

Unlocking the bootloader performs another full factory reset and erases everything on the tablet again.

</details>

<details>
<summary><b>2. 📴 Google Play Store</b></summary>
<br>

Disabling the Play Store does not disable Google Play Services or remove organizational device management. It also does not guarantee that applications cannot be installed through other methods.

</details>

<details>
<summary><b>3. 📦 Aurora Store Limitations</b></summary>
<br>

Aurora Store does not provide every feature of the official Play Store. Paid applications, certain Google-dependent applications, and some account-based services may not work as expected.

</details>

<details>
<summary><b>4. ⚙️ Developer Options</b></summary>
<br>

Developer Options and USB Debugging are advanced Android features. Incorrect use can affect device security and stability.

</details>

<details>
<summary><b>5. 🔐 Device Authorization</b></summary>
<br>

Only follow these instructions on a device you own or are authorized to modify. Do not use them to evade school, workplace, or government device-management policies.

</details>

<details>
<summary><b>6. 📄 No Warranty</b></summary>
<br>

These guides are provided for educational purposes. Firmware updates, Android versions, and manufacturer changes may affect the steps described here. There is no guarantee that every procedure will work on every Lava S91 tablet.

</details>

<details>
<summary><b>7. 🔓 Bootloader Unlock and Root</b></summary>
<br>

Unlocking the bootloader and rooting typically voids any warranty, can trip Play Integrity and banking-app checks, and carries a real risk of bricking the tablet if a step is done incorrectly. This is an optional, advanced path. Only attempt it if you are comfortable using ADB and Fastboot and accept the risk.

</details>

---

<div align="center">


⭐ *If this guide helped you, consider giving the repo a star.* ⭐

</div>
