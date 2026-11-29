# Balussery Prayer Times — Dark AMOLED Edition

This is the complete Android Studio project for the redesigned Balussery Regional Prayer Times app.

## Design update
- AMOLED-black interface with emerald-green accents.
- Circular next-prayer countdown with a live progress ring.
- Horizontal prayer cards; the next prayer is highlighted.
- Calendar/date selection and bottom navigation shortcuts.
- Existing Malayalam labels, offline timetable, Shafi Asr timings, prayer alerts, MP3 picker and test sound are retained.

## Important timetable behaviour
Prayer times are loaded from `app/src/main/assets/prayer_times.json`. They are transcribed values from the supplied Balussery timetable and are not recalculated. Sunrise is displayed but is not counted as one of the five prayer alerts. The app uses Asia/Kolkata (IST).

## Build APK with GitHub Actions
1. Upload the **contents** of this folder to the root of your GitHub repository (not the parent folder).
2. Commit and push. The workflow at `.github/workflows/android-build.yml` starts automatically.
3. Open the repository's **Actions** tab.
4. Open the completed **Build Balussery Prayer Times APK** run.
5. Download the `Balussery-Prayer-Times-APK` artifact, unzip it and install `app-debug.apk`.

You can also choose **Actions → Build Balussery Prayer Times APK → Run workflow** to build manually.

## Project details
- Native Android Java; no third-party runtime libraries.
- Application ID: `in.balussery.prayertimes` (kept unchanged so this can update the existing app when signing keys match).
- Minimum Android: 6.0 (API 23).
- Compile SDK: 35; Android Gradle Plugin 8.6.1; Gradle 8.7; JDK 17.
- No internet permission is required for prayer times.

## Notification permissions
On Android 13+, allow notifications. On Android 12+, allow Alarms & reminders if prompted. Exact delivery can still be affected by Android and device battery-management policies.

## Release note
The GitHub workflow creates a debug APK for testing. A Play Store/release APK should be signed with your private release key. Do not share that key or its passwords.
