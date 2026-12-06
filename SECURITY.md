# Security

## Session handling

- Sign-in returns an HttpOnly `session_token` cookie (30 days). The client stores it in secure storage (iOS Keychain / Android Keystore) and sends it as a `Cookie` header with every request.
- The cookie is never logged, displayed, or included in error messages.
- On first run after this update, a cookie previously stored in `SharedPreferences` is moved into secure storage and the old plaintext copy is deleted. Keep the device lock screen on: secure storage on iOS is protected by the device passcode, and on Android by the Keystore.
- Signing out ends the server session and clears the stored cookie.
- Signing out also records a persistent sign-out marker (`teledrive_logged_out` in `SharedPreferences`) **before** attempting deletion. While the marker is set, the app refuses to use any stored cookie — including one whose deletion from secure storage failed — and retries the deletion on every launch, verifying by reading the key back, until the deletion is confirmed. The marker is cleared only after confirmed deletion or after a new sign-in whose cookie was successfully written. If the new sign-in's cookie cannot be written, the marker is kept so the old cookie cannot reappear.
- Residual limitation: durable sign-out needs at least one of the two stores to work — either secure-storage deletion succeeds, or the marker is saved. If **both** fail at once (secure deletion fails and the marker itself cannot be saved), the old cookie may be used again after a restart. That requires `SharedPreferences` itself to be broken, in which case the app can barely function at all; it is documented here rather than claimed away.

## Telegram sign-in

- OTP codes are single-use and valid for 10 minutes. Never share a code with anyone, including anyone claiming to be support.
- If the account has a two-factor password, it is required in addition to the OTP.
- If Telegram revokes the session, the app shows the disconnected state and asks you to sign in to Telegram again. This is expected behavior, not an app bug.

## Transport

- The app only accepts `https://` server addresses. A plain `http://` address is rejected before anything is sent, so credentials and the session cookie are never transmitted over an unencrypted connection. Never enter credentials on an untrusted server.
- The client does not implement certificate pinning.

## Reporting a vulnerability

Open an issue in this repository with a clear description of the problem and steps to reproduce. Do not include credentials, session cookies, OTP codes, or server secrets in the report.

## For contributors

- Never commit credentials, session cookies, API keys, or server configuration to this repository.
- The session cookie value must never appear in logs, screenshots, or issue reports.
- The repository has no `.gitignore` yet — take care not to commit generated platform folders (`android/`, `ios/`), build output (`build/`), or the decoded `assets/app_icon.png` (see [BUILDING.md](BUILDING.md)).
