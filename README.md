# LolaSpeak: complete offline package

Everything needed to build and run LolaSpeak on a PC with **no internet**. The PC needs only **JDK 21** and the
**Android SDK** (platform 36, build-tools 35.0.0, platform-tools) installed. Copy this whole folder to the offline
PC (any drive or path), set `JAVA_HOME` and `ANDROID_HOME`, and run `build_release.bat`.

| Folder | What it is |
|---|---|
| `LolaSpeak/` | the Android project: app, videocache, shared (Kotlin Multiplatform engine), web, tools, docs |
| `LolaSpeak/offline/maven-repo/` | every Gradle plugin and library the build needs (Maven layout) |
| `LolaSpeak/gradle/wrapper/gradle-9.4.1-bin.zip` | the Gradle distribution (the wrapper uses it by relative path) |
| `LolaSpeak/db/backend_no_tran.db` | the fresh content database (English only, no user progress), DB v21 |
| `LolaSpeak/obb/content/` | the content pack sources (database, media, speech models, episode audio, tutor content) |
| `LolaSpeak/released_version/` | ready-made signed APKs + `main.607.com.lolaspeak.lolaspeak.obb` |
| `app_image_data/` | every picture the app shows (after the avatar step) |
| `signing/debug.keystore` | the key the released APKs are signed with (Android debug key, password `android`) |
| `build_release.bat` | one-click build |

## Build

```
build_release.bat          rem signed release APKs (arm64-v8a, armeabi-v7a, x86_64) + OBB -> output\
build_release.bat debug    rem debug APKs -> LolaSpeak\app\build\outputs\apk\debug
```

Without `JAVA_HOME` / `ANDROID_HOME` the script tries `C:\Program Files\Java\jdk-21` and
`%LOCALAPPDATA%\Android\Sdk`. It writes
`LolaSpeak/local.properties`, runs `gradlew --offline assembleRelease packageObb`, then signs with `zipalign` +
`apksigner`. Gradle itself comes from `LolaSpeak/gradle/wrapper/gradle-9.4.1-bin.zip` (same file as `H:/gradle_server`); the
first build unpacks it into the normal Gradle home (`%USERPROFILE%\.gradle`, or `GRADLE_USER_HOME`) and takes
about 20 minutes. No Gradle install and no Gradle cache need to be copied.

To open the project in Android Studio (offline): open `LolaSpeak/`, set the Gradle JDK to JDK 21, and turn on Gradle offline mode.

## Install on a device or emulator

```
adb install -r output\LolaSpeak-x86_64.apk
adb shell mkdir -p /sdcard/Android/obb/com.lolaspeak.lolaspeak
adb push output\main.607.com.lolaspeak.lolaspeak.obb /sdcard/Android/obb/com.lolaspeak.lolaspeak/
```

Push the OBB before the first launch. The app copies `backend_no_tran.db` from the OBB on the first start and begins
from the start (onboarding). A device that already has LolaSpeak keeps its progress; to start fresh, clear the app
data first (`adb shell pm clear com.lolaspeak.lolaspeak`).

## Notes

- The server credentials in the code are blanked; the app runs fully offline and does not use them.
- For Google Play, sign with your own release key instead of `signing/debug.keystore`.
- Rebuilding content (pictures, audio, DB) is described in `LolaSpeak/README.md`. The Python tools need Python 3.12
  with Pillow and OpenCV (not included). The original media source `H:/lola_media` is not part of this package.
