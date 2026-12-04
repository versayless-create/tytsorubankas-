# ForSuzan – Installation Guide

App name: **ForSuzan** · Package: `com.forsuzan.questionbank` · Min. Android 8.0 · Works fully offline (no internet permission)

## Option A – Get the APK with GitHub (no software needed, ~5 minutes)
1. Create a free account at github.com and make a **new empty repository** (private is fine).
2. Click **Add file → Upload files**, drag in the **contents** of this project folder
   (including the hidden `.github` folder – easiest is to unzip, open the folder, select everything, drag in).
   The `index.html` is 12 MB; that is fine for GitHub.
3. Commit. Open the **Actions** tab → **Build ForSuzan APK** (it starts automatically; or press *Run workflow*).
4. After ~3–5 min open the finished run → **Artifacts → ForSuzan-APK** → download the zip → inside is **ForSuzan.apk**.

## Option B – Build with Android Studio
1. Install Android Studio (Hedgehog or newer), **File → Open** → select this folder.
2. Let Gradle sync (needs internet once). Then **Build → Build APK(s)**.
3. APK appears at `app/build/outputs/apk/debug/ForSuzan-debug.apk`.

## Install on the phone
1. Copy `ForSuzan.apk` to the phone (USB, Drive, WhatsApp to yourself…).
2. Open it from the Files app. If asked, allow **“Install unknown apps”** for that app.
3. Tap **Install** → **Open**.

## Notes
* Progress (current subject/test, question, selected answers, checked state, theme) is saved automatically and restored on next launch.
  Starting a test again resets it, exactly like the original page.
* Android back button: summary → question → test list → home → exit.
* The question bank itself is the unchanged original HTML (`app/src/main/assets/www/index.html`);
  only a small clearly-marked script (`android-shim`) was appended at the end for saving progress and the back button.
* The APK is signed with the standard Android debug key – fine for personal use. (Not for Play Store upload.)
