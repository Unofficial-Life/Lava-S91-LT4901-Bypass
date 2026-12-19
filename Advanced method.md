<div align="center">

# 📱 Lava S91 Tablet

## Advanced Method

*Unlock the bootloader and root with Magisk, KernelSU, or APatch.*

<br>

[README](README.md) •
[Beginner Method](Beginner%20Method.md) •
[Custom ROM](About%20Custom%20ROM.md)

</div>

---

## 🛠️ Bootloader Unlock and Root Access *(Optional)*

> [!NOTE]
> This section is for people who want full root access (Magisk, KernelSU, or APatch) instead of — or in addition to — the beginner method. You can still keep the Play Store if you prefer; rooting does not require removing it. **Complete the [beginner method](Beginner%20Method.md) only as far as needed before starting the advanced path.**

```mermaid
flowchart LR
    A([⚙️ Dev Options + USB Debugging<br/>completed in Beginner Step 5]) --> B([💻 adb devices])
    B --> C([🔁 adb reboot bootloader])
    C --> D([🔓 fastboot oem unlock])
    D --> E([🌱 Patch boot.img<br/>Magisk / KernelSU / APatch])
    E --> F([⚡ fastboot flash boot])
    F --> G{Play Store or<br/>De-Google?}
    G -->|Keep Play Store| H([📦 noogle-magisk +<br/>LSPosed + FakeGApps])
    G -->|Fully De-Google| I([🧩 noogle-magisk →<br/>microG module])
```

| Step | Task | Where |
| :---: | :--- | :--- |
| **9.1** | Confirm Developer Options + USB Debugging | On the tablet |
| **9.2** | Install Platform Tools, confirm `adb devices` | On your PC |
| **9.3** | Reboot to bootloader, `fastboot oem unlock` | PC ↔ Tablet |
| **9.4** | Root with Magisk / KernelSU / APatch | PC ↔ Tablet |
| **9.5** | Decide: keep Play Store or de-Google | On the tablet |

---

### 9.1 ✅ Prerequisites

Before starting, make sure you've already completed:

- [**Beginner Method Step 5**](Beginner%20Method.md#5-️-enable-developer-options--usb-debugging) — **Developer Options** enabled and **USB Debugging** turned on.
- A **PC** (Windows, macOS, or Linux) with a USB cable.
- [**Android Platform Tools**](https://developer.android.com/tools/releases/platform-tools) (adb + fastboot) downloaded and extracted.
- [**Orignal Firmware/Rom**](https://xdaforums.com/attachments/lava_tab_s91_lt4901_mt6768_sw_v_v10_hw_v1-0_261024-zip.6421518/) - download the firmware and extract **_boot.img_** or **_init_boot.img according_** to your preference

> [!CAUTION]
> Unlocking the bootloader performs **another full factory reset** and will erase everything on the tablet again. Back up anything you've set up since Step 6 of the beginner method.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

### 9.2 💻 Confirm the Tablet Is Detected

1. Connect the tablet to your PC with a USB cable.
2. On the tablet, allow **USB debugging** when the authorization prompt appears.
3. On your PC, open a terminal in the `platform-tools` folder and run:

   ```bash
   adb devices
   ```

4. Your tablet's serial number should appear in the list. If it shows `unauthorized`, check the tablet's screen and tap **Allow**.


<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

### 9.3 🔓 Unlock the Bootloader

> [!WARNING]
> **Unlocking the bootloader may void your warranty proceed with caution.**

1. Reboot the tablet into the bootloader:

   ```bash
   adb reboot bootloader
   ```

2. Once the tablet shows the **Fastboot** screen, confirm your PC can still see it:

   ```bash
   fastboot devices
   ```

3. Unlock the bootloader:

   ```bash
   fastboot oem unlock
   ```

4. Confirm the unlock **on the tablet's screen** using the Volume/Power keys if prompted.
5. The tablet will wipe itself again and reboot automatically — this is expected.

> [!WARNING]
> An unlocked bootloader is less secure and will likely trip **Play Integrity** checks. Banking apps, some games, and other apps that check device integrity may refuse to run.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

### 9.4 🌱 Root with Magisk, KernelSU, or APatch

With the bootloader unlocked, pick **one** rooting method:

| Tool | Link | Style |
| :--- | :--- | :--- |
| **Magisk** | [github.com/topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) | Systemless, most widely supported |
| **KernelSU** | [kernelsu.org](https://kernelsu.org/) | Kernel-based root |
| **APatch** | [github.com/bmax121/APatch](https://github.com/bmax121/APatch) | Kernel-patch based root |

General flow (follow your chosen tool's own guide for exact details):

1. Pull the tablet's current boot image, usually `boot.img` or `init_boot.img`.
2. Use your chosen tool's app to **patch** that image.
3. Copy the patched image back to your PC.
4. Flash it:

   ```bash
   fastboot flash boot patched_boot.img
   ```

   or

   ```bash
   fastboot flash init_boot patched_init_boot.img
   ```


5. Set the active slot to **A** if the patched image is flashed to SLOT A:

   ```bash
   fastboot --set-active=a
   ```

6. Format the userdata partition:

   ```bash
   fastboot format userdata
   ```

7. Reboot:

   ```bash
   fastboot reboot
   ```

8. Open the rooting app you installed and confirm it detects root successfully.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

### 9.5 🔀 Decide: Keep the Play Store, or Fully De-Google

> [!TIP]
> Once you're rooted, use **[noogle-magisk](https://github.com/SelfRef/noogle-magisk)** and follow its own guide:
>
> - To **de-Google**, install its Noogle microG module to replace Google Services with microG.
> - To **keep the Play Store**, skip that module (or pair it with LSPosed + FakeGApps, as the repository's guide describes, to keep Play Integrity checks passing).

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

<div align="right">

[⬅️ Back to README](README.md) • [📘 Beginner Method](Beginner%20Method.md)

Questions about the guide? Ask the [Lava S91 community on Telegram](https://t.me/Lava_S91).

</div>
