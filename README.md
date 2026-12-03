# AA-Karbit

**Android Auto Bridge – Indonesian Edition**

AA-Karbit is an Android application project inspired by AA-Bridge, bringing Android Auto connectivity features with an Indonesian touch.

## Download

[![Latest Release](https://img.shields.io/github/v/release/usmanargit/AA-Karbit-releases?label=Latest%20Version)](https://github.com/usmanargit/AA-Karbit-releases/releases/latest)

**[Download AA-Karbit – Latest Version](https://github.com/usmanargit/AA-Karbit-releases/releases/latest)**

Download the latest APK from the **Assets** section.

---

## Will It Work in My Car?

AA-Karbit is intended for compatible head units that use phone-mirroring applications such as CarbitLink, EasyConnection, or QDLink.

Compatibility depends on the head unit hardware, firmware, phone-link application version, smartphone, and connection method.

### Tested

The following devices have been tested:

- **2026 Geely Emgrand** (Egypt, EC-KY-4350 head unit): tested over USB and Wireless.
- One other CarbitLink head unit: tested over USB.
- **2026 Geely Emgrand** with QDLink: tested over USB.

### Reported Working by Owners

The following vehicles have been reported working by their owners:

- Geely Atlas Pro 2023 (CarbitLink, USB).
- Livan X3 Pro (CarbitLink).
- Chery Tiggo 8 (QDLink).
- BAIC BJ30.
- Changan CS35 Plus.

### Potentially Compatible Vehicles

Many vehicles in Indonesia and other Asian markets use CarbitLink or EasyConnection-based phone mirroring instead of factory-integrated Android Auto or Apple CarPlay.

The following list is a compatibility reference based on available vehicle information, adapter listings, and owner guides. These vehicles have **not all been tested with AA-Karbit**.

#### Indonesia Market

| Brand | Models | Approx. Model Years |
|---|---|---|
| Suzuki | All New Ertiga / Ertiga Hybrid | 2022–present |
| Suzuki | XL7 / New XL7 Hybrid | 2020–present |
| Wuling | Early-generation Almaz / Non-RS | 2019–2021 |
| BAIC | BJ40 Plus / X55-II | 2024–present |
| Jetour | Dashing / X70 Plus | 2024–present |

**Notes:**
- Suzuki Ertiga and XL7 variants may use CarbitLink or EasyConnection depending on head unit configuration.
- Early Wuling Almaz models use Wuling Link with Easy Connect. Newer Almaz RS variants may offer factory Android Auto and Apple CarPlay.
- BAIC and Jetour head unit configurations may vary by market and software version.

#### Asian & Global Markets

| Brand | Potentially Compatible Models | Approx. Model Years |
|---|---|---|
| Chery | Tiggo 4 Pro, X3 Pro, X70, X90 | 2020–2024 |
| Geely | Atlas Pro, Azkarra, Emgrand Pro, GX3 Pro, Tugella, Monjaro | 2020–2024 |
| Changan | Alsvin, CS15, CS35 Plus, CS85, Hunter | 2020–2024 |
| GAC Motor | GS3, GS4, GS8, M8 | 2020–2024 |
| Hongqi | H5, H9, HS5 | 2020–2024 |
| Proton | Saga MC2, Persona MC2, Iriz MC3, X50, X70, S70 | 2021–2024 |
| Perodua | Ativa, Myvi, Alza, Axia, Bezza | 2021–2023 |

#### Android Aftermarket Head Units

CarbitLink and EasyConnection may also be available on Android aftermarket head units.

Some brands and products reported with similar phone-mirroring applications include:

- Orca
- DHD
- Sansui
- Kramat Motor

These products may vary by manufacturer, hardware revision, firmware, and installed application version.

#### USB Adapter Ecosystem

Some dedicated USB adapters, such as **NCP0036** and **WIZCAR T01**, are marketed to provide Android Auto or Apple CarPlay functionality through compatible CarbitLink head units.

These adapters are separate products and are not required by AA-Karbit. Their compatibility and supported CarbitLink versions should be checked with the respective manufacturers.

**Important Compatibility Notice:** A vehicle appearing in this list does not guarantee that AA-Karbit will work. The actual phone-link application and head unit implementation matter more than the vehicle brand or model alone.

### Tried It in Your Car?

We welcome compatibility reports from users.

Open an [Issue on GitHub](https://github.com/alimorgaan/AA-Bridge/issues) and include:

- Car make, model, and year.
- Head unit model, if available.
- Phone-link application name shown on the head unit.
- Connection method: USB or Wireless.
- Result: working or not working.

Your feedback helps expand the compatibility list.

---

## What You Need

Before using AA-Karbit, make sure you have:

- An Android 10 or newer smartphone with Android Auto.
- A car head unit with CarbitLink, EasyConnection, QDLink, or a compatible phone-link application.
- A USB data cable for wired connection, or Wi-Fi enabled for wireless connection.

---

## Installation Guide

### 1. Download and Install APK

1. Open the [AA-Karbit Latest Release](https://github.com/usmanargit/AA-Karbit-releases/releases/latest) page.
2. Download `AA-Karbit-vX.X.X.apk` from the **Assets** section.
3. Open the downloaded APK file.
4. If Android displays a security warning, enable **Install unknown apps** for your browser or download manager.
5. Return to the installer and tap **Install**.
6. Once installation is complete, open AA-Karbit.

### 2. Initial Setup

When opening AA-Karbit for the first time:

1. Follow the setup instructions displayed in the application.
2. Grant the required permissions, if requested:
   - Notifications
   - Location
   - Microphone
3. Make sure Bluetooth and Wi-Fi are enabled.

Permission requirements may vary depending on your Android version and device.

### 3. Enable Android Auto Developer Mode

Android Auto Developer Mode is required to access the Head Unit Server feature.

1. Open **Android Auto Settings** on your smartphone.
2. Scroll to the **Version** section.
3. Tap the Version information approximately 10 times until Developer Mode is enabled.
4. Open the three-dot menu (⋮) in Android Auto Settings.
5. Select **Start head unit server**.

If the option does not appear, make sure Developer Mode has been enabled successfully.

### 4. Connect to Your Car

Choose one of the following connection methods.

#### Option A — USB Connection

1. Turn on your car's head unit.
2. Open **EasyConnection / CarbitLink / QDLink** on the head unit.
3. Connect your smartphone to the head unit's USB port using a data cable.
4. If Android asks which application should handle the USB connection, select **AA-Karbit**.
5. Select **Always** if you want Android to remember this preference.
6. Wait until Android Auto appears on the head unit screen.

#### Option B — Wireless Connection

1. Turn on your car's head unit.
2. Open **EasyConnection / CarbitLink / QDLink** on the head unit.
3. Make sure Bluetooth and Wi-Fi are enabled on your smartphone.
4. Open AA-Karbit.
5. Select **Connect without a cable**.
6. Select the detected head unit or car device.
7. Wait until the connection process is complete and Android Auto appears.

Keep your smartphone close to the head unit during the initial pairing process.

### 5. Bluetooth Audio

For music, navigation, and phone calls to use your car speakers:

1. Open Bluetooth Settings on your smartphone.
2. Pair your smartphone with your car's head unit.
3. Make sure the device status shows **Connected**.
4. Select the car's Bluetooth device as the audio output if necessary.

**Note:** Bluetooth audio connectivity may still be required even when Android Auto uses USB or Wireless.

---

## Daily Usage

After completing the initial setup:

**USB**
- Connect your smartphone to the head unit's USB port.
- Android Auto should start connecting automatically if the USB configuration is saved.

**Wireless**
- Enable Bluetooth and Wi-Fi.
- Open AA-Karbit.
- Select Wireless Connection and wait until connected.

---

## Troubleshooting

| Problem | Possible Solution |
|---|---|
| Android Auto needs a tap | Open the Android Auto notification and start the Head Unit Server again. |
| Stuck on Starting | Open Settings → Apps → Android Auto → Force Stop, then start the server again. |
| Head unit not detected | Make sure the head unit is on the Phone Link screen and Wi-Fi is enabled. |
| USB not detected | Use a USB cable that supports data transfer, not charging only. |
| No audio from car speakers | Check the Bluetooth connection between your phone and head unit. |
| Connection keeps dropping | Reopen AA-Karbit and retry the connection process. |

Android menu names may vary depending on the smartphone brand and Android version.

---

## Release Verification

Each release includes a SHA-256 checksum file to help verify the integrity of the downloaded APK.

See [All Releases](https://github.com/usmanargit/AA-Karbit-releases/releases) for version history and release notes.

---

## About the Developer

Developed by **Usman AR**.

Software Engineer focused on Industrial IoT, software development, and system integration.

🌐 **Website:** [https://usmanar.com/](https://usmanar.com/)

---

## Disclaimer

AA-Karbit is an independent community project. It is not affiliated with, endorsed by, or officially associated with Google, Android Auto, CarbitLink, EasyConnection, QDLink, or any vehicle manufacturer.

Please configure and operate the application only while your vehicle is safely parked. Do not interact with the application while driving.

---

<p align="center">
  Made with care by <a href="https://usmanar.com/">Usman AR</a>
</p>
