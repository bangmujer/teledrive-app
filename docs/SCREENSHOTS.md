# Screenshots

This repository currently contains **no screenshots**. Do not fabricate any: capture them from the running app.

## Screens to capture

Capture each screen on a phone (Android and iOS if both are available; one platform is enough to start). Portrait orientation, system UI hidden where possible, no personal files visible — use test files with neutral names.

| # | Screen | How to reach it | What it should show |
|---|---|---|---|
| 1 | Login | Fresh install, no session | Server address field, username/password, TeleDrive branding |
| 2 | Telegram login | After web login, Telegram not connected | Phone field, OTP flow state |
| 3 | Home / Dashboard | Signed in, Telegram connected | Stats card (file count, total size), category chips, folder + file list |
| 4 | File preview | Open an image or video from Home | In-app preview (image zoom or video player) |
| 5 | Sync settings | Home → settings icon | Mode dropdown, interval, last-sync line, Sync Now button |

## File placement and format

- Save captures under `docs/screenshots/` (create the folder), as PNG.
- Keep each image at the device's native screenshot width; do not upscale. Aim for files under ~500 KB each (use a PNG optimizer if needed).
- Name them `01-login.png`, `02-telegram-login.png`, `03-home.png`, `04-preview.png`, `05-sync-settings.png`.

## Wiring them into the README

Once the files exist, replace the placeholder note in the README's Screenshots section with:

```markdown
![Login](docs/screenshots/01-login.png)
![Home and dashboard](docs/screenshots/03-home.png)
![File preview](docs/screenshots/04-preview.png)
![Sync settings](docs/screenshots/05-sync-settings.png)
```

Keep it to 2–4 images in the README; the full set stays in `docs/screenshots/`.

## Note on the app icon

The only image asset in the repository is `assets/app_icon.png.b64` — a base64-encoded launcher icon source, decoded by CI. It is not a screenshot and must not be presented as one.
