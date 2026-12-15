<div align="center">

# 📱 Lava S91 Tablet

## Custom ROM & GSI Information

[General Information](README.md) •
[Beginner Method](Beginner%20Method.md) •
[Advanced Method](Advanced%20method.md)

<br>

![Android](https://img.shields.io/badge/Android-15-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Project Treble](https://img.shields.io/badge/Project-Treble-2563eb?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Experimental-f97316?style=for-the-badge)

</div>

---

> [!CAUTION]
> **This page describes an experimental, unverified procedure.**
>
> I have not personally tested or verified the linked GSI installation guide. A failed installation may cause data loss, bootloops, loss of hardware functionality or permanent device damage.

---

## Overview

| Option | Availability | Expected Experience |
| :--- | :--- | :--- |
| **Device-specific custom ROM** | Not publicly available | Not recommended without dedicated kernels, drivers and device trees |
| **Generic System Image (GSI)** | Potentially available | Experimental; hardware compatibility may be incomplete |

---

## Device-Specific ROM Status

There does not appear to be a publicly available custom ROM developed specifically for the **Lava S91 (LT4901)**.

This is likely due to limited developer interest and the absence of publicly available device-specific kernel sources, device trees and an established development community.

A dedicated ROM requires:

- Publicly available device trees
- Compatible kernel sources
- Vendor and hardware drivers
- Tested partition layouts
- An active community or dedicated maintainer
- Extensive hardware and software testing

---

## Project Treble GSI Option

The Lava S91 supports **Project Treble**, which allows a compatible Generic System Image to run on top of the device's existing vendor implementation.

I found a shared guide describing installation of **LineageOS 22.2 (Android 15) GSI** on the Lava S91 (LT4901).

> [!NOTE]
> A GSI replaces or modifies the system partition. It does not provide or include the missing device-specific drivers, fixes and configuration files that may be required for complete hardware support.

---

## Before Proceeding

- Unlock the bootloader using the [Advanced Method](Advanced%20method.md).
- Confirm that the GSI is compatible with the tablet's architecture and Android 15/VNDK requirements.
- Create a complete backup of all important data.
- Check whether a local copy of the stock firmware is available for recovery.
- Ensure the device has sufficient battery and a reliable USB connection.
- Proceed only if you understand ADB, Fastboot and partition management.

> [!WARNING]
> The bootloader unlock process may wipe the device and can void the warranty. If recovery files are unavailable, an incompatible or interrupted flash may leave the tablet unusable.

---

## Known Risks

| Risk | Impact |
| :--- | :--- |
| Data loss | Factory resets and partition changes may erase all local data |
| Bootloop | An incompatible GSI may prevent Android from starting |
| Bricked device | Recovery may be difficult or impossible |
| Incomplete hardware support | Wi-Fi, Bluetooth, cameras, audio, sensors or cellular features may fail |
| Software instability | Apps may crash or behave unexpectedly |
| Security impact | The bootloader may remain unlocked and device integrity may be reduced |
| Warranty impact | Unlocking or flashing the device may void manufacturer support |

> [!IMPORTANT]
> Do not proceed unless you accept the possibility of permanently losing access to the device. Successful installation is **not guaranteed**.

---

## Installation Resources

| Resource | Purpose |
| :--- | :--- |
| [Shared installation guide](https://docs.google.com/document/d/1Tzpd_w1B5jDkjWjPHt_kE2AiytPnZyLh/edit) | Community-shared GSI installation instructions |
| [Related Reddit source](https://www.reddit.com/r/FRPtools/s/acHM9JRWF8) | Original discussion and source reference |

These resources are for research and testing only. They are not official Lava or LineageOS procedures. Compatibility is not guaranteed across all Lava S91 variants or firmware builds.

---

<div align="right">

[⬅️ Back to README](README.md) •
[📘 Beginner Method](Beginner%20Method.md) •
[🛠️ Advanced Method](Advanced%20method.md)

</div>
