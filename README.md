# NerdyTimeMonitor

Fully offline Android screen-time analytics. No INTERNET permission, no cloud, no accounts.

## Build the APK (GitHub)
1. Create a repo, upload everything in this folder (keep the `.github` folder).
2. Open the **Actions** tab, run **Build NerdyTimeMonitor APK** (it also runs on every push).
3. Open the finished run, download the artifact **NerdyTimeMonitor-apk**, unzip, install the APK.

## First run
- Grant **Usage Access** when asked.
- Allow notifications (Android 13+).
- Settings > turn off battery optimization for the app, and enable Autostart on Xiaomi/Oppo/Vivo/Realme/Samsung-type phones so unlock logging keeps running.

## Privacy
- Manifest has no INTERNET permission: the app cannot send data anywhere.
- Data lives in the app's private sandbox, cloud backup is disabled, screenshots/recents preview are blocked (FLAG_SECURE), optional salted-hash PIN lock.
