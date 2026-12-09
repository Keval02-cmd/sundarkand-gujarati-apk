# સુંદરકાંડ ગુજરાતી (Sundarkand Gujarati) — Web/PWA & Android APK

Offline-first Gujarati Sundarkand reader built with pure HTML/CSS/JavaScript (`www/`) and packaged for Android with Capacitor + GitHub Actions.

## Features

- **Gujarati Reader + Bhavarth**: Organized by Prasangs with distinct styling for Shloka, Chaupai, and Doha, plus toggleable Gujarati Bhavarth.
- **Offline Ready (PWA)**: Service worker (`www/sw.js`) and `www/manifest.json` cache the app for offline reading.
- **Reading Comfort**: Light, Sepia, and Dark themes; font size slider (`16px`–`30px`); smooth **Auto-Scroll** with adjustable speed.
- **Navigation & Personalization**: Prasang drawer, quick chips, instant search, bookmarks, and "Continue Reading" progress saved in `localStorage`.

## Preview Locally

Because `www/` uses zero build tooling, you can preview it directly:

- With JDK 21 (`jwebserver`, installed on this machine):
  ```powershell
  & "$env:JAVA_HOME\bin\jwebserver.exe" -d .\www -p 8080
  ```
  Then open `http://127.0.0.1:8080`.
- Or with Node.js (if installed):
  ```powershell
  npx serve www
  ```

## Build Android APK

### Option 1: Automatic Build on GitHub (Recommended if Android Studio isn't installed locally)

1. Push this repository to GitHub (`main` or `master` branch).
2. Open the **Actions** tab and run/inspect the **Build Android APK** workflow (`.github/workflows/build-apk.yml`).
3. Download the generated `sundarkand-gujarati-debug-apk` artifact (`app-debug.apk`).

### Option 2: Build Locally (Requires Node.js + Android Studio / Android SDK)

```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Then build the APK from Android Studio (**Build > Build Bundle(s) / APK(s) > Build APK(s)**) or via Gradle:

```powershell
cd android
.\gradlew.bat assembleDebug
```

## Extending the Dataset

All verses live in `www/data/sundarkand.js` under `window.SUNDARKAND_SECTIONS`. You can add complete Dohas and Chaupais following the existing `{ id, type, label, text, meaning }` format.
