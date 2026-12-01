# KC Player

[![Platform](https://img.shields.io/badge/platform-Android%20(Kotlin)-3DDC84)](https://developer.android.com)
[![Version](https://img.shields.io/badge/version-1.0.0%20(build%201)-blue)](https://github.com/sujeetg563/KC-Player-Android/releases/tag/v1.0.0)
[![Status](https://img.shields.io/badge/status-active%20development-informational)](https://github.com/sujeetg563/KC-Player-Android/issues)

<br>

<a href="https://github.com/sujeetg563/KC-Player-Android/releases/download/v1.0.0/KC-Player.apk">
  <img src="https://img.shields.io/badge/Download%20APK-KC--Player.apk%20(v1.0.0)-2EA44F?style=for-the-badge&logo=android&logoColor=white" alt="Download KC Player APK">
</a>

**Local Hardware-Accelerated Media Engine**

KC Player is an offline video and music player for Android built in Kotlin and Jetpack Compose, powered by Media3 with FFmpeg/NextLib support. It includes a customizable video player, synced lyrics, **QShot** short clips, a private folder, video downloading, and built-in media tools.

This project is actively under development and may still have bugs or edge cases. Please report issues via [Issues](https://github.com/sujeetg563/KC-Player-Android/issues) or email `sujeetgautam563@gmail.com` with the subject `KC Player Feedback`.

> For GitHub releases, you can verify the official APK using the SHA-256 certificate fingerprint (checked automatically during in-app updates via `version.json`):
>
> `REPLACE_WITH_YOUR_RELEASE_SHA256_FINGERPRINT`

---

## 📥 Download and Install

1. Download `KC-Player.apk` using the button above or from the [v1.0.0 Release](https://github.com/sujeetg563/KC-Player-Android/releases/tag/v1.0.0/KC-Player.apk).
2. Open the file. When Android asks, allow **Install unknown apps** for your browser or file manager.
3. Install and open KC Player, then grant media access once when asked.

**In-App Updates:** KC Player checks `version.json` once a day, on start, and when you tap **Check for updates** in **About**. When a newer build is available, it shows release notes, downloads the APK, verifies its SHA-256 hash, and opens the installer.

> **Security Note:** Only install `KC-Player.apk` from this repository's official Releases page.

---

## ✨ Features

### 🎬 Videos & QShot
* Thumbnails with duration, resolution, and format badges.
* Resume playback with a progress bar on each thumbnail.
* Folders view, list or grid modes, sorting, live search, and remembered view position.
* **QShot:** Short video clips (including clips under 30 seconds) played in a full-screen, story-style viewer with highlight and audio/filter workflows.
* Multi-select with long press (**Select all**, **Private**, **Share**, **Delete**, **Favorite**).

### 🎞️ Video Player
* **Gestures:** Brightness, volume, seek, double-tap seek, and long-press `2x` speed.
* **Icon-Only Shortcuts:** Subtitle, Audio, Speed, Aspect, PiP, Rotate, and Sleep Timer.
* **Customizable Controls:** Separate control layouts for portrait and landscape orientations.
* **Orientation & Aspect Modes:** Auto / Portrait / Landscape rotation; Fit, Fill, Crop, Zoom, and 16:9 aspect modes with width and height adjustment on long press.
* **Fine Controls:** Sliders for speed, brightness, volume, and subtitle settings, plus video mirror and video enhancer.
* **Background & Large Files:** Picture-in-Picture, optional background audio with notification and Bluetooth controls, and support for very large video files.

### 🎵 Music
* **Now Playing Screen:** Seekbar, shuffle, repeat, queue, and sleep timer.
* **Synced Lyrics:** Over album art with current-line highlighting and tap-to-seek; supports show/hide, search, edit, and style switching.
* **Artwork & Tags:** Embedded artwork first with automatic online lookup (cached) for Artists, Albums, and Genres, plus a tag editor with thumbnail and image picker.
* **Equalizer:** System equalizer integration.

### 🧰 Built-in Tools & Video Downloader
* **Video Downloader:** Download videos from direct media links with progress notifications.
* **QShot & Highlights:** Browse short clips and generate/manage video highlights.
* **Status Saver:** WhatsApp statuses in one grid with pull-to-refresh and one-time SAF folder permission.
* **Share & Receive:** Send and receive media over Wi-Fi using a QR code and PIN.
* **Network Stream *(Coming Soon)*:** Play from a URL (HTTP, HLS, DASH) with recent history.

### 🔒 Private Folder
* Locks automatically when you leave the tab.
* **Restore** returns files to their original folder.

### 🎨 Profile and Settings
* Profile photo and name.
* Dedicated pages: **Appearance**, **Video Player**, **Music Player**, **App and Storage**, **About**, **Donate**, and **Contact**.
* Light, Dark, and System themes, accent colors, optional AMOLED Black, and grid options (2 to 6 columns, thumbnail size, badges).

---

## 🔐 Permissions

| Permission | Why |
| :--- | :--- |
| **Media / storage access** | Find and play your videos and music |
| **Notifications (Android 13+)** | Playback and download notifications |
| **Install unknown apps** | Install updates from GitHub Releases |
| **Folder access (SAF)** | Read the WhatsApp statuses folder, asked once |
| **Nearby Wi-Fi devices, Camera** | Share & Receive and QR scanning, asked only when used |
| **Internet** | Network Stream, downloads, artwork lookup, update check |

---

## ⚠️ Known Issues

* **Video Downloader:** Needs a device test and fix (URL validation, redirects, MediaStore save, service).
* **App folder in `Android/data`:** May not appear until the app uses its external files directory.
* **Video enhancer and mirror:** Confirm both work on and off.
* **Landscape layouts:** Confirm Play/Pause and all buttons fit on small screens.
* **Background audio:** Screen-off playback may behave differently across phone brands.
* **Status Saver:** Thumbnails and folder access persistence need verification after restart.

---

## 🛡️ Responsible Use

The Video Downloader supports direct media links only. Download only content you own or have permission to use. KC Player does not include any site-specific bypass or DRM removal.

---

## 💖 Support and Contact

* **Developer:** Sujeet Gautam
* **UPI ID:** `8303660710@upi`
* **Email:** `sujeetgautam563@gmail.com`
* **Subject for bug reports:** `KC Player Feedback`

---

## 📋 Changelog

### `1.0.0` (Build 1)
* First public release: redesigned interface, rebuilt video player, Now Playing screen with synced lyrics, QShot short clips, Private Folder, built-in tools and Video Downloader, themes, and GitHub-based self-update.

---

## 🛠️ Release Process (for the developer)

1. Increase `versionCode` and update `versionName` in `app/build.gradle.kts`.
2. Commit and push to the source repository.
3. Push a tag, for example `v1.0.0`.
4. GitHub Actions builds and signs the APK and publishes `KC-Player.apk` and `version.json` to Releases.
5. Install the APK on a phone and test before sharing the link.

> Never commit the keystore (`*.jks`), passwords, or tokens. Keep two offline backups of the keystore.
