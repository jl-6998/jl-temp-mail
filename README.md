# J.L Temp Mail

A clean, mobile-first temporary email client built with **Flutter** and configured for **one-step GitHub Actions Android APK builds** (no computer required).

## Features

- **Temporary Inboxes:** Automatically creates a disposable email address on first launch, receives incoming mail via **Mail.tm**, supports pull-to-refresh and foreground auto-polling, and renders both rich HTML (sandboxed with JavaScript disabled) and plain-text messages.
- **Multiple Mailboxes & Quick Switching:** Create additional addresses on demand (random or custom username, optional label) and switch between inboxes from the Inbox switcher sheet or the **Mailboxes** tab.
- **Change / Discard Addresses:** Discard your current temporary address and immediately generate a fresh one.
- **Forward & Share to Your Real Email:** Save your permanent email address in **Settings** (or inline when forwarding) and forward any received message via your phone's email app (`mailto:`) or the native OS Share sheet.

## Tech Stack & Why It Was Chosen

- **Flutter (Dart)** — Compiles natively to a standalone Android `.apk` (and iOS `.ipa`) directly inside free **GitHub Actions** runners with zero third-party build accounts or local terminal setup required.
- **[Mail.tm](https://mail.tm) (`https://api.mail.tm`)** — Active, free receive-only disposable email API with **no API key required** out of the box.

## Configuration & API Keys

Runtime settings live in `assets/config.env` (never hardcode real secrets in source code; see `.env.example`):

- `MAIL_API_BASE_URL` — Defaults to `https://api.mail.tm` (also compatible with `https://api.mail.gw`).
- `MAIL_API_KEY` — Leave blank for Mail.tm. If you use a custom provider that requires an API key, add `MAIL_API_KEY` (and optionally `MAIL_API_BASE_URL` / `MAIL_API_KEY_HEADER`) under **GitHub Repo → Settings → Secrets and variables → Actions**, and `build-apk.yml` injects it safely at build time via `--dart-define`.
- `DEFAULT_FORWARD_EMAIL` — Optional default permanent email address (can also be set inside **Settings** in the app).
- `POLL_INTERVAL_MS` — Foreground auto-refresh interval in milliseconds (default `10000`).

## Build & Install APK Using Only Your Phone (GitHub Actions)

1. Upload `jl-temp-mail.zip` to the root of your GitHub repository.
2. Add `.github/workflows/build-apk.yml` to your repository.
3. Open the **Actions** tab on GitHub and wait ~8–12 minutes for **Build J.L Temp Mail APK** to finish.
4. Tap the finished workflow run → scroll to **Artifacts** → download **`J.L-Temp-Mail-APK`**, unzip it, and tap **`app-release.apk`** to install on your phone.

## Local Build (Optional)

```bash
flutter create --platforms=android --org com.jltempmail --project-name jl_temp_mail /tmp/scaffold
cp -r /tmp/scaffold/android ./android
python3 scripts/configure_android.py
flutter pub get
flutter build apk --release
