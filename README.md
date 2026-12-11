# SONORA Android wrapper project

This is an Android Studio project wrapping the existing SONORA local music player in an Android WebView. It is not a compiled APK.

## Build
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`SONORA-Android`) in Android Studio.
3. Wait for Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

The app imports audio through Android's document picker. Music storage and playlists use the WebView's local IndexedDB/localStorage. This initial wrapper does not yet implement a native foreground playback service/media notification, so background playback behavior may vary by Android version and battery settings.
