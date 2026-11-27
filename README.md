# Dufli

<img src="assets/dufli.png" alt="Dufli" width="96" />

[English](README.md) · [Русский](README.ru.md)

**Send photos, videos, documents and other files between Android and Windows over your local network.** Dufli transfers the original files without conversion, using QR pairing and verified delivery. After installation, transfers work without internet, accounts, a cloud relay or analytics.

## Download

| Platform | Download |
|---|---|
| Windows x64 | [Dufli Setup 1.2.0](https://github.com/aleksandrkatilov/Dufli-App/releases/download/v1.2.0/Dufli-Setup-1.2.0.exe) |
| Android 10 or later | [Dufli Android APK 0.4.0](https://github.com/aleksandrkatilov/Dufli-App/releases/download/v1.2.0/Dufli-android-0.4.0.apk) |

[Release notes and files](https://github.com/aleksandrkatilov/Dufli-App/releases/tag/v1.2.0) · [SHA-256 checksums](https://github.com/aleksandrkatilov/Dufli-App/releases/download/v1.2.0/SHA256SUMS.txt)

Windows Setup includes the required .NET runtime and Android APK, and installs for the current Windows user. The Windows binaries are unsigned. The Android APK is debug-signed for direct installation; compatible updates retain the existing signing identity.

## What You Can Do

- Send photos, videos, PDF and Office documents, music, archives and other file types in either direction.
- Send up to **200 files per batch**, **10 GiB per file** and **20 GiB per batch**. Empty files, unknown extensions and extensionless files are supported.
- Pair a phone by QR code and approve it on the PC. File exchange uses certificate-pinned HTTPS and device-specific authorization.
- Share files straight from an Android gallery or file manager to the default paired PC.
- Follow progress, cancel a transfer and retry unfinished files from History. Files already completed in that batch are skipped on retry.
- Choose an English, Russian or system-default interface. Other system languages fall back to English.

Received files are checked against their size and SHA-256 before completion. Dufli does not convert files or extract archives, and received files open only when you choose to open them. To send a folder, first create an archive such as a ZIP.

## Install And Pair

1. Before updating Windows, choose **Exit** in Dufli's tray menu. Closing the main window keeps the receiver running in the tray.
2. Run Windows Setup and choose English or Russian. Existing pairings, settings and history are retained.
3. To install Android from the PC, leave **Show the QR code to download Android on the same Wi-Fi** selected at the end of setup. Connect the phone to the same local network, scan the QR with its camera and install the APK. Android may ask you to permit APK installation for the browser.
4. Keep the download window open until the APK finishes downloading. Its link lasts **15 minutes**; **Refresh QR** creates a new one. The Start menu includes a shortcut to this download window.
5. Open the main Windows app, select a receive folder and choose **Pair a phone**. On Android, choose **Add computer**, scan the QR in the PC's **Pairing** tab and approve the phone on Windows. Then select a default PC on Android.

The APK download QR installs the app; the **Pairing** tab's QR connects devices. Pairing codes last **two minutes** and can be refreshed. Install Android updates over the existing app to retain its private pairings and history.

## Send Files

**Android → Windows:** select files in Gallery, Files or another app, then choose **Share → Dufli**. With a configured default PC and required permissions, sending starts without bringing up Dufli's main screen. Progress and cancellation appear in a notification; results are also available in History. First-time setup retains the shared selection while you configure the connection.

**Windows → Android:** choose the paired phone, drag files into the Windows window or select them with the file picker, and send. Open Dufli on Android and accept the batch. The PC reports completion after the phone confirms verified storage.

Keep Android open for receiving from Windows and for manual sending within the app. System termination and device restrictions can interrupt background transfers; use History to retry unfinished files.

## Your Files And Settings

- Windows receives files into your selected folder. Pairings, settings and history use `%LOCALAPPDATA%\PhotoBridge`.
- Android saves images in `Pictures/PhotoBridge`, videos in `Movies/PhotoBridge` and other files in `Download/PhotoBridge`.
- These existing folder names are retained for compatibility with earlier installations.
- In either app, **Settings → Interface language** changes the language without pairing again.
- Windows uninstall removes installed program files and preserves settings, pairings, history and received files. Removing the Android app clears its private app data, so update it in place when retaining pairings matters.

## Connection Help And Limits

Use the same reachable local network on both devices. Guest Wi-Fi client isolation can block the connection. If a link does not open, check the selected network adapter and network access permissions.

**Allow on private network** starts a separate firewall setup step with Windows confirmation. The rules are limited to this app, the local subnet and the Private network profile. Dufli itself runs as a regular user. The temporary APK download uses port **48730**; file exchange uses **48731** by default or the port selected in Settings.

File exchange uses HTTPS. The temporary APK download link serves only the bundled public APK over local HTTP and stops when its separate download window closes.

The release was tested on Windows 11 x64 and an Android 17 emulator. APK downloading over Wi-Fi was also confirmed on a physical phone. Windows 10, Android 10–12 and full transfer/pairing checks on physical phones require further validation. Android has no permanent background receiver: keep the app open to accept PC transfers.

---

Developer: **Aleksandr Katilov**. This public repository provides downloads, product information and user documentation.

