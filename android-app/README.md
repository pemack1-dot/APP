# Yarn Converter (Android)

A minimal Android wrapper around the yarn/thread count converter
(`app/src/main/assets/index.html`) using a single full-screen `WebView`.
Everything runs offline — no network calls, no backend.

## Build

Requires Android Studio (Giraffe+) or the Android SDK/command-line tools
with API 34 installed. This sandbox has Gradle but no Android SDK, so the
project hasn't been built or tested here — do that step on a machine with
Android Studio.

**Android Studio:** File → Open → select the `android-app` folder, let it
sync, then Run.

**Command line** (with `ANDROID_HOME` set):
```
cd android-app
./gradlew assembleDebug
```
The debug APK lands at `app/build/outputs/apk/debug/app-debug.apk`.

## Updating the converter

The web tool is duplicated at `app/src/main/assets/index.html`. After
editing `yarn-weight-converter/index.html`, copy it over:
```
cp ../yarn-weight-converter/index.html app/src/main/assets/index.html
```
