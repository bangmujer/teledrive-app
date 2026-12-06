# Building TeleDrive

## Prerequisites

- Flutter 3.24.5 (stable). CI pins this version; use the same version locally to match CI behavior.
- Dart SDK `>=3.5.0 <4.0.0` (comes with Flutter).
- For iOS: macOS with Xcode 16.
- For Android: Android SDK with platform tools.

## Repository layout

This repository ships the Dart code only. The Android and iOS platform folders are **not** committed — they are generated at build time, exactly as CI does:

```sh
flutter create . --org com.bangmujer --project-name teledrive --platforms android,ios
```

Run this once after cloning, before any build command. Without it, `flutter build apk` and `flutter build ipa` fail because the platform projects do not exist.

## App icon

The launcher icon source is `assets/app_icon.png.b64` (a base64-encoded PNG; the decoded file is intentionally not committed). CI decodes it and runs the icon generator:

```sh
python3 -c "import base64, pathlib; pathlib.Path('assets/app_icon.png').write_bytes(base64.b64decode(pathlib.Path('assets/app_icon.png.b64').read_text()))"
dart run flutter_launcher_icons
```

If you skip this step, builds still work but use Flutter's default icon.

## Standard checks

```sh
flutter pub get
flutter analyze
flutter test
```

The test suite is a single widget test that the app builds (`test/widget_test.dart`). CI runs `flutter analyze` but does not run `flutter test`.

## Android

```sh
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

There is no APK workflow in CI yet — Android builds are local only. See the remaining recommendations in the audit report if you want one added.

## iOS

```sh
flutter build ipa --release --no-codesign
```

`--no-codesign` produces an `.xcarchive`, not an installable IPA. To package an unsigned IPA by hand — the same steps CI uses:

```sh
mkdir -p build/ios/ipa/Payload
cp -R build/ios/archive/Runner.xcarchive/Products/Applications/*.app build/ios/ipa/Payload/
(cd build/ios/ipa && zip -qr teledrive-unsigned.ipa Payload)
```

Install the unsigned IPA with TrollStore, Feather, ESign, or AltStore.

## Continuous integration

`.github/workflows/build-ipa.yml` — **Build TeleDrive IPA (iOS, unsigned)**:

- Runs on pushes to `main` and on manual dispatch.
- Runner: `macos-15`; Flutter 3.24.5 (stable); selects the latest installed Xcode.
- Generates platform folders if missing, decodes the app icon, runs `flutter analyze`, builds the unsigned IPA, and uploads it as the `teledrive-unsigned-ipa` artifact (retention: 30 days).

There is no Android workflow. There are no releases or tags in this repository; distribution is through CI artifacts and local builds only.
