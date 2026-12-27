# Salon books for Android

The Salon books app, packaged to run on an Android phone (Android 8 or newer) without an internet connection.

## Get the APK

### Option A: Android Studio

1. Install Android Studio from https://developer.android.com/studio
2. Unzip this project. In Android Studio choose **Open** and pick the `salon-books-android` folder.
3. Wait for the first sync to finish. It downloads several items. Accept any prompt to install a missing SDK.
4. Connect your phone with USB debugging on and press **Run**, or open the Terminal tab and run `gradlew assembleRelease` (`./gradlew assembleRelease` on Mac or Linux).
5. The APK is at `app/build/outputs/apk/release/app-release.apk`.

### Option B: GitHub, with nothing to install

1. Create a **private** repository at https://github.com/new
2. Choose **uploading an existing file** and drag in everything *inside* the `salon-books-android` folder.
3. Check that `.github/workflows/build.yml` was uploaded. Mac hides folders that start with a dot: press Cmd+Shift+. in Finder to show them.
4. Open the **Actions** tab. When "Build APK" has a green tick, open it and download **SalonBooks-apk**.
5. Unzip the download to get the APK.

## Install it

Copy the APK to the phone, open it, and allow installs from that app when Android asks.

## Look after your books

- Records and photos are stored only on the phone. They do not sync with the Claude version.
- **Uninstalling the app deletes the books.** Save a backup first: Settings > Save a backup.
- Android's own Google backup, if it is on, may include the records but not the receipt photos. Use the in-app backup for both.

## Keep the `signing` folder private and safe

It holds the key and password that let a new version update the app already on the phone. If you lose it, you can only install a new version by uninstalling the old one. Anyone who has it could make a fake update, so never put it in a public repository.

## Update the app

Raise `versionCode` in `app/build.gradle` by 1, build again, and install over the old version. Your books stay.

## What is where

| Path | What it is |
|---|---|
| `app/src/main/assets/index.html` | The app's screens and calculations |
| `app/src/main/assets/android.js` | Connects the screens to the phone's storage |
| `app/src/main/java/com/salonbooks/app/MainActivity.java` | Camera, files, Back button |
| `app/src/main/java/com/salonbooks/app/Books.java` | Saved records, backup and restore |
