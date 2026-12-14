# Gumball Audio — Android APK & Offline PWA Project

This package contains the complete offline **Gumball Audio** app ready to compile into an Android `.apk` using **Capacitor**.

## Option 1: Build APK Automatically in the Cloud (No Android Studio Needed)
1. Upload this unzipped folder to a new GitHub repository (branch `main`).
2. Open the **Actions** tab in GitHub — the included `.github/workflows/build-apk.yml` workflow will automatically build the APK.
3. Download **`gumball-audio-debug-apk`** from the workflow run artifacts and install `app-debug.apk` on your Android phone.

## Option 2: Build APK Locally with Android Studio
Requires Node.js (v18+) and Android Studio:
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio, go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Option 3: Install Instantly on Android Without Building an APK (Offline PWA)
Host the `www/` folder on any HTTPS static host (like GitHub Pages or Netlify), open it in Chrome on Android, and tap **Add to Home screen / Install app**. It runs full-screen offline with background playback and Bluetooth/lock-screen controls.
