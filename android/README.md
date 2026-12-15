# Meraki Hotels & Resorts — Android App

Native Android wrapper app for the Meraki Hotels & Resorts web experience.

## What this app does

- Launches a branded Meraki mobile app (splash screen + native shell).
- Loads the live production site: `https://meraki-hotels-resorts.vercel.app/`.
- Falls back to the bundled local web experience (`app/src/main/assets/www/`) when the network is unavailable.
- Keeps booking, concierge, and browsing flows inside the app; opens external links (tel/mailto/other domains) in the appropriate external app.

## Project details

- **Package:** `com.meraki.hotels`
- **Min SDK:** 24 (Android 7.0)
- **Target SDK:** 35
- **Stack:** Kotlin, AndroidX, Material 3, WebView

## Build locally (Android Studio)

1. Install **Android Studio** (latest stable) and the Android SDK.
2. Open the `android/` folder in Android Studio.
3. Let Gradle sync finish.
4. Run on a device/emulator, or build an APK:
   - **Build > Build Bundle(s) / APK(s) > Build APK(s)**

The debug APK will be at:

```
android/app/build/outputs/apk/debug/app-debug.apk
```

## Build with command line

From the `android/` directory (requires JDK 17 + Android SDK):

```bash
gradle assembleDebug
```

## Build via GitHub Actions

This repo includes a workflow at `.github/workflows/build-android.yml` that builds a debug APK and uploads it as an artifact.

- Push to GitHub (or run the workflow manually via **Actions > Build Android APK > Run workflow**).
- Download the `meraki-hotels-debug-apk` artifact from the workflow run.

## Updating the web content

The app bundles a copy of the site in `app/src/main/assets/www/`.

When you update the main site, sync these files:

- `index.html` -> `android/app/src/main/assets/www/index.html`
- `favicon.svg` -> `android/app/src/main/assets/www/favicon.svg`
- `site.webmanifest` -> `android/app/src/main/assets/www/site.webmanifest`

> Note: the bundled `index.html` uses relative asset paths (`./favicon.svg`, `./site.webmanifest`) so it works from Android assets. Keep that when updating the bundled copy.

## Release notes (for production)

- Configure a signing keystore and a `release` signing config before publishing.
- Update `versionCode` / `versionName` in `app/build.gradle.kts` for each release.
- If you use a custom domain, update `REMOTE_URL` in `MainActivity.kt`.
- For Play Store publishing, generate an AAB: `gradle bundleRelease`.
