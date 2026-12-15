# Road of Immortals V2.1.1a — Android WebView Wrapper

This is a ready-to-build Android project wrapping `Road of Immortals V2.1.1a (CSU-GaMEE)` into a native Android WebView app.

## What's Configured
- **Offline HTML/JS/CSS bundle** inside `app/src/main/assets/index.html`
- **LocalStorage Autosave** enabled (`domStorageEnabled = true`)
- **JS `alert()` & `confirm()` support** via `WebChromeClient`
- **Internet permission** enabled for DiceBear avatars & textures
- **Mobile touch controls** added to the Diamond Grinder (Block Game) minigame
- **Dark theme** matching `#050505` status/navigation bars
- **Double-tap Back to exit** to prevent accidental game exits

## Option 1: Build APK with Android Studio (Local)
1. Extract this `.zip` folder.
2. Open **Android Studio** -> **Open** -> select the extracted `RoadOfImmortals-Android` folder.
3. Wait for Gradle Sync to finish.
4. Go to **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.
5. Your installable APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Option 2: Build APK Without Android Studio (Free via GitHub Actions)
1. Create a new repository on GitHub (public or private).
2. Upload all files inside `RoadOfImmortals-Android/` to the repository (including the `.github` folder).
3. Go to the **Actions** tab -> select **Build Android APK** -> click **Run workflow**.
4. Once it finishes (~2 minutes), download the `RoadOfImmortals-debug-apk` artifact and install the `.apk` on your Android phone.
