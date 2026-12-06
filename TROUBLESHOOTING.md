# Troubleshooting

## Sign-in problems

### "Username atau password salah"

- Check the server address at the top of the login screen. It must be a running TeleDrive server (default: `https://teledrive.mjr-dev.my.id`).
- Check that the username and password are the same account you use in the browser.

### Session expired — the app returns to the login screen

The session cookie lasts 30 days. Sign in again; this is expected after expiry.

## Telegram problems

### Banner: "Telegram belum terhubung"

Telegram is disconnected. Open the Telegram login screen from the banner and sign in again.

### OTP code never arrives, or verification fails

- The phone number must start with `+` (for example `+62…`).
- The code is valid for 10 minutes and can be used once. Request a new code if it expired.
- If the account has a two-factor password, enter it in the password field before verifying.

### Telegram revoked the session

If Telegram ends the session on its side, the app shows the disconnected state and asks for a fresh Telegram sign-in. This is outside the app's control.

## Sync

### "Sync Sekarang" is greyed out

Sync mode is `off`. Mode `off` also blocks manual sync by design — change the mode to Manual or Automatic first.

### Sync runs but no new files appear

Sync only indexes files that are already in the connected Telegram account. Check that Telegram is connected and that the files exist in the account.

## Files

### Upload fails

- Check that Telegram is connected (uploads go through the server, which needs Telegram).
- Very large files can hit the 10-minute request timeout. Try a smaller file or a better connection.

### Download or preview fails

- Previews download the file to a temporary directory first, so a failed download also means a failed preview.
- If the file was deleted from Telegram outside the app, the server index may still list it until the next sync.

### A file I deleted is still listed

Refresh the view (pull to refresh). If it persists, run Sync Now to rebuild the index from Telegram.

## Build problems

### `flutter build apk` / `flutter build ipa` fails with a missing platform project

This repository does not commit Android or iOS platform folders. Generate them first:

```sh
flutter create . --org com.bangmujer --project-name teledrive --platforms android,ios
```

### `flutter build ipa --no-codesign` produces no IPA

That is expected: `--no-codesign` produces an `.xcarchive` only. Package the IPA by hand — see [BUILDING.md](BUILDING.md#ios).

### There is no APK in CI artifacts

No APK workflow is configured in this repository yet. Build the APK locally — see [BUILDING.md](BUILDING.md#android).
