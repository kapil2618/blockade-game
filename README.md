# Blockade (2, 3 & 4 Player Offline) — Android APK Kit

## Build APK in the Cloud (GitHub Actions)
1. Unzip and push `blockade-apk` to a new GitHub repo:
   ```bash
   cd blockade-apk
   git init -b main
   git add .
   git commit -m "Initial Blockade APK"
   git remote add origin https://github.com/<your-username>/blockade-offline.git
   git push -u origin main
   ```
2. Open the **Actions** tab on GitHub, wait ~2-3 minutes for **Build Blockade Android APK** to finish, and download **blockade-android-apk** from **Artifacts**.
3. Unzip it and install `app-debug.apk` on your Android phone.
