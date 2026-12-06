<div align="center">

# TeleDrive

**Your Telegram files, with the feel of a modern drive.**

[![Flutter](https://img.shields.io/badge/Flutter-3.24.5-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.5-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![iOS](https://img.shields.io/badge/iOS-unsigned%20IPA-000000?logo=apple&logoColor=white)](BUILDING.md#ios)

</div>

## Overview

TeleDrive is a Flutter client for the TeleDrive backend: a personal file drive whose files are stored in your own Telegram account. Instead of a chat history, you get folders, search, categories, and previews — a drive interface over Telegram storage.

Sign in with your TeleDrive web account, connect Telegram once with an OTP code, and browse, upload, download, share, and preview your files from your phone. A configurable sync keeps the file index up to date, on demand or on a schedule.

This repository contains the Flutter client only (Android and iOS). The backend is a separate FastAPI service and is not included here. The app defaults to `https://teledrive.mjr-dev.my.id`; the server address can be changed on the login screen to point at any compatible TeleDrive server.

## Screenshots

> No screenshots are included in this repository yet. [docs/SCREENSHOTS.md](docs/SCREENSHOTS.md) lists the exact screens to capture and how to add them.

## Features

### Sign in and Telegram

- Web account sign-in with a session cookie (stored on the device for 30 days); the server address is configurable on the login screen.
- In-app Telegram sign-in: OTP code (Indonesian +62 numbers, single-use, valid for 10 minutes), with two-factor password support when the account has one.
- Connection status is shown in the app; if Telegram disconnects, a banner points back to the Telegram login screen.

### Files and folders

- Browse nested folders with breadcrumbs; create, rename, and delete folders.
- Search across all files; filter by category (Image, Document, Audio, Video, Archive, Other); sort by newest, oldest, name, or size; list or grid view.
- Dashboard with total file count, total size, and per-category counts.

### File actions

- Upload files to the current folder.
- Download and share through the system share sheet.
- Create share links (`/shared/<token>`).
- Delete files — this also removes them from Telegram.
- Extract ZIP archives on the server.
- View file details (size, category, upload time, file ID).

### In-app preview

- Images with zoom, video and audio playback with seek controls, PDF reading with page navigation, and plain-text and code viewing.

### Sync

- Manual, automatic, or off. Automatic interval of 1, 5, 15, 30, or 60 minutes.
- Sync Now on demand (disabled while sync is off) and a last-sync summary.

## Platform Compatibility

| Platform | Status | Notes |
|---|---|---|
| Android | Supported | Android (via Flutter). Build locally; no APK workflow is configured in CI yet. |
| iOS | Supported | Unsigned IPA built by GitHub Actions; install with TrollStore, Feather, ESign, or AltStore. |
| Web, macOS, Windows, Linux | Not supported | This client targets Android and iOS only. |

## Installation

### iOS — unsigned IPA from CI

1. Open [Actions](https://github.com/bangmujer/teledrive-app/actions) in this repository and run **Build TeleDrive IPA (iOS, unsigned)**. It also runs on every push to `main`.
2. Download the `teledrive-unsigned-ipa` artifact (kept for 30 days).
3. Sideload the IPA with TrollStore, Feather, ESign, or AltStore.

### Android — build locally

No APK workflow is configured in this repository yet. Build the APK yourself — see [BUILDING.md](BUILDING.md#android).

### First run

1. Open the app and enter the server address (default `https://teledrive.mjr-dev.my.id`), your TeleDrive web username, and password.
2. Connect Telegram: enter your phone number (`+62…`), then the OTP code sent to Telegram — and your two-factor password if the account has one.

## Development

- Flutter 3.24.5 (stable) and Dart SDK `>=3.5.0 <4.0.0`.
- `flutter pub get`
- `flutter analyze`
- `flutter test`
- This repository ships the Dart code only — Android and iOS platform folders are generated at build time. Full build instructions: [BUILDING.md](BUILDING.md).
- Client architecture and the backend API contract: [ARCHITECTURE.md](ARCHITECTURE.md).

## Privacy & Security

- The session cookie is stored on the device and is never logged or displayed. Files are stored in your own Telegram account; the server keeps a metadata index. The client contains no analytics, ads, or tracking.
- Details: [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md).

## Documentation

- [BUILDING.md](BUILDING.md) — build instructions, local and CI
- [ARCHITECTURE.md](ARCHITECTURE.md) — client architecture and backend API contract
- [PRIVACY.md](PRIVACY.md) — data handling
- [SECURITY.md](SECURITY.md) — security notes and vulnerability reporting
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — common problems
- [CHANGELOG.md](CHANGELOG.md) — release history

## License

No license has been specified for this repository.

---

<p align="center">Maintained by Bang Mujer — MJR LABS.</p>
