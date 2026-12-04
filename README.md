# NNineBot Android App

Android WebView wrapper for https://nninebot.netlify.app/.

## Download the APK

After a successful GitHub Actions run, open **Actions → Build Android APK** and download the `nninebot-debug-apk` artifact.

## Build locally

Install JDK 17 and Gradle 8.9, then run:

```bash
gradle assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
