# Dark Desktop Launcher

A dark, desktop-inspired Android launcher starter project for tablets such as Redmi Pad 2.

## Included
- Android HOME launcher entry point (choose it as the Home app after installation).
- Dark desktop layout with clock/date, app grid, Start-style app drawer and bottom dock.
- Long-press an app tile to hide it from this launcher or open Android App Info.
- Hidden apps remain installed. Android does not let an ordinary launcher silently disable arbitrary packages; use Android App Info and the system's Disable button where available.

## Build APK
1. Install Android Studio (current stable) on a Windows, macOS or Linux computer.
2. Open this folder as an existing Gradle project.
3. Let Android Studio install the Android SDK 35 and sync Gradle.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Transfer `app/build/outputs/apk/debug/app-debug.apk` to the Redmi Pad 2 and install it. You may need to allow installation from the file manager.
6. Press Home and select **Dark Desktop** as the default Home app.

## Notes / limitations
- This is a source project, not a precompiled APK. An Android SDK/Gradle build environment is required to produce the APK.
- Android package visibility and manufacturer restrictions can affect the app list.
- Hiding is launcher-only. The app does not uninstall, freeze or silently disable packages.
- For a real release, add a settings screen for unhide/reorder, wallpaper picker, adaptive tablet layouts and accessibility testing.
