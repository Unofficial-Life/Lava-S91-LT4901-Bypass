<div align="center">

# 📱 Lava S91 Tablet

## Beginner Method

*Factory reset → Safe Mode setup → Play Store off → Aurora Store → your own look.*

<br>

[README](README.md) •
[Advanced Method](Advanced%20method.md) •
[Custom ROM](About%20Custom%20ROM.md)

</div>

---

> [!IMPORTANT]
> **You will not be able to use the Google Play Store after Step 4.**
>
> Use Aurora Store in Step 7 for apps from the Play catalog without an account if you sign in anonymously.

## Setup Flow

```mermaid
flowchart LR
    A([1. Factory Reset]) --> B([2. Boot into Safe Mode])
    B --> C([3. Complete Initial Setup])
    C --> D([4. Disable Play Store])
    D --> E([5. Enable Developer Options])
    E --> F([6. Restart Tablet])
    F --> G([7. Install Aurora Store])
    G --> H([8. Change Wallpaper])
```

| Step | Action | Required |
| :---: | :--- | :---: |
| **1–3** | Reset, enter Safe Mode and complete setup | Yes |
| **4** | Disable Google Play Store | Yes |
| **5** | Configure Developer Options and USB debugging | No |
| **6–8** | Restart, install Aurora Store and personalize | Yes |

<div align="center">

[🔄 Reset](#1--factory-reset) •
[🛡️ Safe Mode](#2-️-boot-into-safe-mode) •
[🚀 Setup](#3--initial-android-setup-safe-mode) •
[📴 Play Store](#4--disable-google-play-store) •
[⚙️ Developer](#5-️-enable-developer-options--usb-debugging) •
[📦 Aurora](#7--install-aurora-store) •
[🖼️ Wallpaper](#8-️-change-the-wallpaper)

</div>

---

## 1. 🔄 Factory Reset

First, we'll perform a clean factory reset.

1. Completely power off the tablet.
2. Press and hold **Volume Up + Power** simultaneously.
3. Once the Lava logo appears, remove your finger from the power button, **keep pressing and holding Volume Up** until the boot mode menu appears.

   The **Select Boot Mode** screen lists *Recovery Mode*, *Fastboot Mode* and *Normal Boot*. Press **Volume Up** to move the arrow (`<<<==`) to **Recovery Mode**, then press **Volume Down** to confirm.

   Controls on this screen:

   | Button | Action |
   | :--- | :--- |
   | 🔼 **Volume Up** | Move |
   | 🔽 **Volume Down** | Select |

   <p align="center">
     <img src="Screenshots/Beginner Method/Device Boot Mode Screen.png" width="520" alt="Select Boot Mode screen"><br>
     <sub><i>Select Boot Mode screen</i></sub>
   </p>

4. The **Android Recovery** screen will appear. The controls are different here:

   | Button | Action |
   | :--- | :--- |
   | 🔼 / 🔽 **Volume Up / Down** | Move |
   | ⏻ **Power** | Select |

   <p align="center">
     <img src="Screenshots/Beginner Method/Android Recovery Menu Device.png" width="520" alt="Android Recovery menu"><br>
     <sub><i>Android Recovery menu</i></sub>
   </p>

5. Use **Volume Up / Down** to highlight **Wipe data / Factory reset**, then press **Power** to select it (the wording may differ).

   <p align="center">
     <img src="Screenshots/Beginner Method/Android Recovery Factory Reset Menu.png" width="520" alt="Wipe data / factory reset highlighted"><br>
     <sub><i>Wipe data / factory reset highlighted</i></sub>
   </p>

6. Confirm the operation the same way (**Volume Up / Down** to move, **Power** to select).
7. Once completed, highlight **Reboot system now** with **Volume Up / Down** and select it with **Power**.

   <p align="center">
     <img src="Screenshots/Beginner Method/Android Recovery Wipe Complete.png" width="520" alt="Reboot system now highlighted in Android Recovery"><br>
     <sub><i>Reboot system now</i></sub>
   </p>

The tablet will restart.

> [!CAUTION]
> A factory reset permanently erases locally stored data. Back up anything important beforehand. It may also trigger Factory Reset Protection (FRP), requiring the previously associated Google account.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 2. 🛡️ Boot into Safe Mode

> [!IMPORTANT]
> **Enter Safe Mode before starting the initial Android setup.**
>
> Do not complete the initial setup in normal mode. We need to enter Safe Mode first.

After the factory reset and first reboot:

1. Wait for the tablet to start.
2. Press and hold the **Power button + volume up** until the power menu appears.

3. You should see options such as:
   - 🚨 Emergency
   - 🔁 Restart
   - ⏻ Power off
4. **Press and hold the Restart option** on the screen.

5. A confirmation message should appear asking whether you want to reboot into Safe Mode.

   <p align="center">
     <img src="Screenshots/Beginner Method/Tablet Safe Mode Dialog.png" width="460" alt="Reboot to safe mode prompt"><br>
     <sub><i>Reboot to safe mode prompt</i></sub>
   </p>

6. Tap **OK**.
7. Wait for the tablet to restart.

### ✅ Verify Safe Mode

Look at the **bottom-left corner** of the screen. You should see:

`Safe mode`

<p align="center">
  <img src="Screenshots/Beginner Method/Android Tablet Safe Mode Home Screen.png" width="360" alt="Safe mode label in the bottom-left corner of the Hello screen"><br>
  <sub><i>The "Safe mode" label in the bottom-left corner</i></sub>
</p>

If this label is visible, you've successfully entered Safe Mode.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 3. 🚀 Initial Android Setup (Safe Mode)

Now that the tablet is running in Safe Mode, complete the initial Android setup.

1. Tap **Start** on the welcome screen.
2. Follow the initial setup instructions.
3. Connect to a Wi-Fi network or mobile hotspot when requested.
4. Continue through the setup screens.
5. Complete setup and wait until the home screen appears.

> [!IMPORTANT]
> **The moment you reach the home screen, immediately turn OFF Wi-Fi!**
>
> 1. Swipe down from the top of the screen.
> 2. Open Quick Settings.
> 3. Turn off Wi-Fi.
>
> Do this as quickly as possible to prevent unnecessary background downloads.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 4. 📴 Disable Google Play Store

**Do this immediately after turning off Wi-Fi. Don't delay this step.**

1. Open the app drawer.
2. Locate **Google Play Store**.
3. Long-press its icon.
4. Select **App info**.
5. Tap **Disable** or **Disable app**, if available.
6. Confirm your selection.

### ✅ Verify that it worked

1. Open Settings.
2. Navigate to **Apps → See all apps → Google Play Store**.
3. Check the available button.

If it displays **Enable**, the Play Store is currently disabled.

<p align="center">
  <img src="Screenshots/Beginner Method/Google Play Store App Info Screen.png" width="420" alt="Google Play Store App Info screen with the Enable button"><br>
  <sub><i>The <b>Enable</b> button means the Play Store is disabled</i></sub>
</p>

> [!TIP]
> Complete this step as quickly as possible after reaching the home screen. Keep Wi-Fi turned off while configuring the tablet.

> [!NOTE]
> Safe Mode temporarily disables third-party applications. Disabling the Play Store does not remove Google Play Services, organizational device management, or guarantee that applications cannot be installed through other mechanisms.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 5. ⚙️ Enable Developer Options & USB Debugging *(Optional required for Advanced Method)*

After successfully disabling the Play Store, you can configure Developer Options.

### 🔓 Enable Developer Options

1. Open Settings.
2. Navigate to **About tablet**.
3. Locate **Build number**.
4. Tap Build number repeatedly (usually seven times).
5. Enter your PIN or password if requested.
6. Wait for the confirmation that Developer Options are enabled.

### 🔌 Enable USB Debugging *(Required for the Advanced Method)*

1. Return to Settings.
2. Open **System → Developer options** (the location may vary).
3. Find **USB debugging**.
4. Turn it on.
5. Confirm the prompt.

USB Debugging allows you to connect the tablet to a computer using ADB.

> [!TIP]
> Only enable USB Debugging when needed. Avoid authorizing unfamiliar computers and disable it when you're finished.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 6. 🔁 Restart the Tablet

Once you've finished configuring everything:

1. Press and hold the Power button.
2. Select Restart.
3. Allow Android to boot normally.

The tablet should now exit Safe Mode. Check that the **Safe mode** label is no longer visible in the bottom-left corner.

🎉 You're ready to install your applications!

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 7. 📦 Install Aurora Store

Aurora Store is an alternative client for accessing applications available through Google Play.

1. Open Chrome or another browser.
2. Visit the official Aurora Store project: **[auroraoss.com](https://auroraoss.com/)**
3. Download the latest available APK from an official source.
4. Open the downloaded APK.
5. If prompted, allow your browser to install unknown applications.
6. Complete the installation. Make sure the installer identifies the app as **Aurora Store**.
7. Open Aurora Store.
8. Select **Anonymous** sign-in if you don't want to sign in with a Google account.

You can now browse and download supported applications through Aurora Store.

> [!IMPORTANT]
> Aurora Store is not a complete replacement for Google Play Services. Some applications may require Google Play Services, Google account authentication, licensed purchases, or other Google components to function correctly.

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

---

## 8. 🖼️ Change the Wallpaper *(Optional)*

Let's personalize the tablet.

1. Open your Photos or Gallery application.
2. Select the image you want to use.
3. Open the image options.
4. Navigate to **Wallpaper & style** or **Set as wallpaper**.
5. Select **Change wallpaper** if prompted.
6. Choose **By photos**.
7. Select your preferred image.
8. Preview and adjust it.
9. Choose one of the following:

   | Option | Where it applies |
   | :--- | :--- |
   | 🏠 Home screen | Behind your apps |
   | 🔒 Lock screen | When the tablet is locked |
   | 🏠🔒 Home screen and lock screen | Both |

**That's it! Your wallpaper is now customized.** 🎨

<div align="right"><a href="#-lava-s91-tablet">⬆ back to top</a></div>

<div align="right">

[⬅️ Back to README](README.md) • [🛠️ Advanced Method](Advanced%20method.md)

</div>
