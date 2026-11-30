# BetOnTheGo (Android)

A native Android wrapper (WebView) around the BetOnTheGo app. The whole app is bundled in
`app/src/main/assets/index.html`, so it opens instantly and works offline
(fonts fall back to system fonts when offline).

## Build the APK (Android Studio, easiest)
1. Install Android Studio (https://developer.android.com/studio).
2. File > Open > select this `BetOnTheGo-Android` folder. Let Gradle sync finish.
3. Plug in a phone (USB debugging on) or start an emulator, then press Run.
4. For a file you can share: Build > Build Bundle(s)/APK(s) > Build APK(s).
   Output: `app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and install it
   (allow "install unknown apps" when asked).

## Build from the command line
With JDK 17 and the Android SDK installed (ANDROID_HOME set):
    gradle wrapper --gradle-version 8.7
    ./gradlew assembleDebug

## Updating the app
Replace `app/src/main/assets/index.html` with a new version and rebuild.
