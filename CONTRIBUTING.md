# Contributing

## Getting started

1. Install Flutter 3.24.5 (stable) — the version CI pins.
2. Clone the repository and generate the platform folders (they are not committed):

   ```sh
   flutter create . --org com.bangmujer --project-name teledrive --platforms android,ios
   ```

3. Install dependencies and run the checks:

   ```sh
   flutter pub get
   flutter analyze
   flutter test
   ```

Full build instructions: [BUILDING.md](BUILDING.md).

## Guidelines

- Keep the client thin: new server behavior belongs in the backend; the app only consumes the API in `lib/api/teledrive_api.dart`.
- Do not present planned features as available. If a feature is not wired to the UI, say so in the code and the docs.
- Documentation is in English; the app interface is in Indonesian.
- Never commit credentials, session cookies, API keys, or server configuration.
- Do not commit generated platform folders (`android/`, `ios/`), build output (`build/`), or the decoded `assets/app_icon.png`.

## Pull requests

- Branch from `main`, keep changes focused, and describe what you verified.
- Run `flutter analyze` and `flutter test` before opening a PR.
- Update the docs in the same PR when behavior changes.
