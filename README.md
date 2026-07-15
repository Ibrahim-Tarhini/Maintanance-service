# Lebanese Maintenance Services — Mobile App

Flutter customer-facing app for the Lebanese Maintenance Services marketplace. Talks to a new
JSON REST API layer added under `senior/senior/api/` in the PHP backend (the original PHP pages
are untouched and still work exactly as before).

## Architecture

```
lib/
  main.dart                    Entry point (just calls runApp)
  app.dart                     MaterialApp, theme, top-level Provider wiring
  core/
    config.dart                 API base URL / media URL helper — EDIT THIS for your network
    constants/                  App-wide colors and shared strings
    routes/app_routes.dart      Centralized navigation (AppRoutes.toX(context, ...))
    utils/parsing.dart          Defensive JSON parsing helpers
  data/
    api/                       ApiClient + ApiException (HTTP layer)
    models/                    Plain data classes (Customer, ServiceRequest, etc.)
  services/                    One class per concern, pure API wrappers, no state
    auth/                      login/register/logout/password-reset/session
    catalog_service.dart, requests_service.dart, chat_service.dart, profile_service.dart
  providers/                   ChangeNotifiers — hold UI state, delegate to services
  presentation/                One folder per screen (login/, register/, home/, ...)
  widgets/                     Shared reusable widgets (PrimaryButton, StatusBadge, ...)
```

## One-time setup

1. **Point the app at your backend.** Edit `lib/core/config.dart` — `apiBaseUrl` must be your
   machine's LAN IP (not `localhost`) so a phone or emulator can reach it, e.g.
   `http://192.168.0.104/senior/api`.
2. **Run the DB migration once**, from the `senior/senior/api/_lib/` folder:
   ```
   php migrate.php
   ```
   This creates two new tables (`api_tokens`, `api_password_reset_codes`) used only by the
   mobile API — nothing else in the database is touched.
3. **Install packages**:
   ```
   flutter pub get
   ```

## Running

- **Fastest way to check the UI**: `flutter run -d chrome` (or `flutter build web` + serve
  `build/web`). No Android toolchain required.
- **Android emulator/device**: `flutter run -d <device-id>` (see `flutter devices`). The first
  Android build downloads the Gradle distribution and Android NDK (~1 GB combined) — this can be
  slow/flaky on a poor connection. If a build fails with an NDK error, delete
  `%LOCALAPPDATA%\Android\Sdk\ndk\<version>` and retry; Gradle will re-download it cleanly.
- **iOS simulator/device**: requires a Mac with Xcode (the `ios/` folder in this repo can't be
  built from Windows). On the Mac: `flutter pub get`, then `open ios/Runner.xcworkspace` once to
  let Xcode resolve signing, then `flutter run -d <simulator-or-device-id>`. Bundle id is
  `com.lebanesemaintenance.lebaneseMaintenanceServices` — change the Team under Signing &
  Capabilities in Xcode before running on a physical device.

## Notes

- Auth uses bearer tokens (not cookies), stored in secure storage — independent from the PHP
  web app's session-based login.
- Only the customer-facing flow is implemented (browse providers, submit/track requests, chat,
  profile). Provider and admin dashboards remain web-only.
- `senior/senior/api/requests/create.php` requires at least one problem photo per request
  (mirrors the existing web form's validation) — the "Request Service" sheet enforces this too.