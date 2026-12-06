# Privacy

## What this app stores on your device

| Data | Where | Why |
|---|---|---|
| Server address | `SharedPreferences` (`teledrive_base_url`) | So you do not have to re-enter it at every login. |
| Session cookie (`session_token`) | Secure storage (iOS Keychain / Android Keystore) | Keeps you signed in for 30 days. On first run after this update, a cookie previously stored in `SharedPreferences` is moved here and the old copy is deleted. |
| Sign-out marker | `SharedPreferences` (`teledrive_logged_out`) | Set when you sign out. While it is set, the app refuses to use any stored cookie — including one whose deletion from secure storage failed — and retries the deletion on every launch until it is confirmed gone. It is cleared only after confirmed deletion or a successful new sign-in. |
| Downloaded and previewed files | Temporary directory | Previews and downloads are written to a temp file first, then opened or shared. |

Nothing else is stored locally. There is no local database and no cached copy of your file list — it is fetched from the server on every load.

## Where your files live

File contents are stored as messages in **your own Telegram account**. The TeleDrive server keeps a metadata index (file names, sizes, folders, categories, upload times, share tokens) so the app can browse and search them. Deleting a file in the app removes it from Telegram and from the server index.

## What the app sends to the server

- Your username and password at web sign-in.
- Your phone number and OTP code (and two-factor password, if any) at Telegram sign-in.
- File uploads, and the API calls listed in [ARCHITECTURE.md](ARCHITECTURE.md).
- The session cookie with every request.

## What the app does not do

- No analytics, no crash reporting, no advertising, no tracking.
- No third-party SDKs beyond the Flutter packages in `pubspec.yaml` (`http`, `shared_preferences`, `flutter_secure_storage`, `file_picker`, `path_provider`, `share_plus`, `video_player`, `just_audio`, `flutter_pdfview`).
- No access to contacts, location, camera, or microphone. The file picker only opens the system picker when you choose to upload.
- The session cookie is never logged or displayed by the app. OTP codes are single-use, valid for 10 minutes, and never stored.

## Server trust

The app talks to whatever server address is configured — by default `https://teledrive.mjr-dev.my.id`. Only `https://` addresses are accepted — plain `http://` addresses are rejected by the app before anything is sent. Your session cookie and files go to that server, so only use a server you operate or trust. If you point the app at a server you do not trust, that server receives your session.

## Removing your data

- **Sign out** in the app: ends the server session and clears the stored cookie on the device. Signing out also records a persistent sign-out marker, so a cookie whose deletion failed is never reused after the app restarts — the app retries the deletion on every launch until it is confirmed gone.
- **Delete a file** in the app: removes it from Telegram and from the server index.
- **Uninstall the app**: removes the stored server address, session cookie, and temporary files from the device.
