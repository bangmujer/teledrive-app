# Changelog

## [1.0.0] — Initial release

The first public version of the TeleDrive Flutter client (`1.0.0+1` in `pubspec.yaml`).

### Added

- Web account sign-in with a 30-day session cookie; server address configurable on the login screen.
- In-app Telegram sign-in (OTP code with two-factor password support) and connection-status handling.
- Dashboard with total file count, total size, and per-category counts.
- Folder browsing with breadcrumbs; create, rename, and delete folders.
- File search, category filter, sorting, and list/grid views.
- File upload, download and system share, share links, delete, and server-side ZIP extraction.
- In-app preview for images, video, audio, PDF, and plain-text/code files.
- Sync settings (manual / automatic / off, 1–60 minute interval) and Sync Now.
- Unsigned IPA builds via GitHub Actions (macOS runner, 30-day artifact retention).
