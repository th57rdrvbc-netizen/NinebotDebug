# NNineBot Android App

Android WebView wrapper for **https://nninebot.netlify.app/**.

## Build APK

Every push to `main` starts GitHub Actions. Open **Actions → Build Android APK → nninebot-debug-apk** to download the APK.

You can also build locally:

```bash
./gradlew assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`
