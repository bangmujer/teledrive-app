# TeleDrive Architecture

## System overview

```
┌──────────────────────┐      HTTPS + cookie       ┌──────────────────────┐      Telegram API      ┌──────────────┐
│  Flutter client      │ ────────────────────────► │  TeleDrive backend   │ ────────────────────► │  Telegram    │
│  (this repository)   │ ◄──────────────────────── │  FastAPI service     │ ◄──────────────────── │  (your       │
│  Android + iOS       │        JSON responses     │  (separate service,  │        messages        │   account)   │
└──────────────────────┘                           │   not in this repo)  │                        └──────────────┘
```

- **File contents** are stored as messages in the user's own Telegram account.
- **The backend** keeps a metadata index (folders, file names, sizes, categories, share tokens) and serves it over a REST API.
- **This repository** is the Flutter client only. It talks to the backend over HTTPS (only `https://` addresses are accepted; plain `http://` is rejected) and never talks to Telegram directly.

The default backend is `https://teledrive.mjr-dev.my.id`. The address is configurable in the app (login screen), so the client works against any compatible TeleDrive server.

## Client layers

| Path | Responsibility |
|---|---|
| `lib/main.dart` | Entry point. Initializes the API client, routes to Home or Login based on the stored session, and provides shared error/info helpers. |
| `lib/api/teledrive_api.dart` | The entire backend API: HTTP calls, session-cookie handling, and error mapping. |
| `lib/models.dart` | JSON models for folders, files, dashboard stats, Telegram status, and sync settings. |
| `lib/screens/login_screen.dart` | Web sign-in; server address, username, password. |
| `lib/screens/telegram_login_screen.dart` | Telegram OTP sign-in and connection status. |
| `lib/screens/home_screen.dart` | Dashboard, folder browsing, search, categories, sorting, file actions, upload. |
| `lib/screens/sync_settings_screen.dart` | Sync mode, interval, and Sync Now. |
| `lib/screens/file_preview_screen.dart` | In-app preview: image, video, audio, PDF, text. |
| `lib/theme.dart` | Design system: teal palette, glass cards and background, page transitions. |

State is kept in `StatefulWidget`s with direct API calls; there is no state-management package and no local database. The only persisted state is the server address (in `SharedPreferences`, `teledrive_base_url`), the session cookie (in secure storage — iOS Keychain / Android Keystore), and the sign-out marker (in `SharedPreferences`, `teledrive_logged_out`).

## Authentication

### Web sign-in

`POST /login` with form fields `username` and `password`. The backend answers `303` with a `Set-Cookie` header carrying the `session_token` cookie (HttpOnly, 30 days). The client disables redirect following for this request on purpose: following the redirect would lose the `Set-Cookie` header from the 303 response. Every later request sends the stored cookie as a `Cookie` header.

`GET /logout` ends the server session; the client then clears the stored cookie.

### Telegram sign-in

The backend owns the Telegram session. The client drives it through three endpoints:

| Step | Endpoint |
|---|---|
| Request OTP | `POST /api/telegram/request-code` (`phone_number`, must start with `+`) |
| Verify OTP (+ 2FA password) | `POST /api/telegram/verify-code` (`phone_code`, `password`) |
| Cancel | `POST /api/telegram/cancel` |

The OTP is single-use and valid for 10 minutes. `GET /api/telegram/status` reports whether Telegram is connected, whether a code is pending, whether a two-factor password is needed, and a masked phone number.

### Gating

Most dashboard endpoints require **both** the web session and a connected Telegram account. When Telegram is disconnected, the backend answers `503`; the client shows a banner and routes to the Telegram login screen. `/api/sync-settings` and `/api/telegram/status` are intentionally not Telegram-gated.

## Backend API contract

Base URL: the configured server address. All calls use a 30-second timeout unless noted.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/login` | Web sign-in (form). Returns 303 + `session_token` cookie. |
| `GET` | `/logout` | End the web session. |
| `GET` | `/api/telegram/status` | Telegram connection status. |
| `POST` | `/api/telegram/request-code` | Send an OTP code. |
| `POST` | `/api/telegram/verify-code` | Verify OTP (+ 2FA password). |
| `POST` | `/api/telegram/cancel` | Cancel the Telegram login flow. |
| `GET` | `/api/dashboard` | Total files/size, per-category counts, chart data. |
| `GET` | `/api/content/{folderId}` | Folders and files in a folder. |
| `GET` | `/api/all_folders` | Full folder list (used for navigation). |
| `GET` | `/api/search?q=…` | Search files by name. |
| `GET` | `/api/category/{name}` | Files in one category. |
| `POST` | `/api/folders` | Create a folder (`name`, `parent_id`). |
| `PUT` | `/api/folders/{id}` | Rename a folder. |
| `DELETE` | `/api/folders/{id}` | Delete a folder. |
| `DELETE` | `/api/files/{dbId}/{messageId}` | Delete a file (also removes it from Telegram). |
| `POST` | `/api/share/{dbId}` | Create a share link (`/shared/<token>`). |
| `POST` | `/api/extract/{dbId}` | Extract a ZIP on the server (120 s timeout; returns the extracted file count). |
| `POST` | `/api/create_file` | Create a text file on the server (`filename`, `content`, `folder_id`). API-only: no screen in the app calls it. |
| `GET` | `/api/sync-settings` | Read sync mode and interval. |
| `POST` | `/api/sync-settings` | Save sync mode and interval. |
| `POST` | `/api/sync` | Sync now (120 s timeout; returns the number of new files). |
| `POST` | `/upload` | Multipart file upload (`file`, `folder_id`; 10 min timeout). |
| `GET` | `/download/{fileId}` | Download a file (streamed to a temporary file; 10 min timeout). |

Error mapping in the client: `401` → session expired, return to login; `503` → Telegram disconnected; anything else → the backend's `detail` message when present.

## Sync model

Sync runs **on the server**, not in the app. The client only configures it (`mode`: `manual` | `auto` | `off`; `interval_minutes`: 1, 5, 15, 30, or 60) and can trigger a run with Sync Now. Settings are stored server-side and survive app restarts. When sync is `off`, the Sync Now button is disabled by design.

## Data models

- `TeleFolder` — `id`, `name`, `parent_id` (0 = root).
- `TeleFile` — `id`, `file_name`, `message_id` (Telegram message), `file_size`, `upload_time`, `folder_id`, `category`, optional `share_token`.
- `FolderContent` — the folders and files of one folder.
- `TelegramStatus` — `connected`, `status`, `detail`, `account`, `pending`, `needs_password`, `phone_masked`.
- `DashboardStats` — `total_files`, `total_size`, per-category counts/sizes, chart labels and values.
- `SyncSettings` — `mode`, `interval_minutes`, `last_sync_at`, `last_sync_added`, `telegram_connected`.

Categories are `Image`, `Document`, `Audio`, `Video`, `Archive`, and `Other`.

## What the client does not do

- No offline mode: the file list is fetched live on every load. Previews download to a temporary directory first; there is no persistent cache.
- No background uploads or downloads; transfers run while the app is open.
- No multi-account support, no biometric lock, no in-app file editing.
- No backend code: deployment and configuration of the FastAPI service are outside this repository.
