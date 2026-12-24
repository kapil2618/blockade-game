# Blockade Game

An offline 2, 3 & 4-player Blockade strategy game wrapped with Capacitor 8 for Android.

## Play in a Browser

Open `www/index.html` directly in any modern web browser. No server or internet connection is required.

## Download the Android APK

1. Open the **Actions** tab in this repository.
2. Select the latest successful **Build Blockade Android APK** workflow run.
3. Under **Artifacts**, download `blockade-android-apk`.
4. Extract the zip and install the APK on your Android device.

## Local Capacitor Setup

Requires Node.js 22 and Java 21 (Temurin).

```bash
npm install
npm run cap:add
npm run cap:assets
npm run cap:sync
```

## Repository Structure

```text
.
├── .github/workflows/build-apk.yml  # GitHub Actions workflow to build the Android APK
├── assets/                          # Source icon and splash assets for Capacitor
├── scripts/                         # Helper build/asset scripts
├── www/                             # Web game files (entry point: www/index.html)
├── capacitor.config.json            # Capacitor configuration
└── package.json                     # Dependencies and npm scripts
```
