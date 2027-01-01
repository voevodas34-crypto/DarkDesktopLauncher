# Build the APK using GitHub Actions (no computer required)

1. In a browser on the tablet, sign in to GitHub and create a **new empty public or private repository** named `DarkDesktopLauncher`. Do not add a README, license or .gitignore.
2. Open the repository and use **Add file → Upload files**. Upload the *contents* of this project folder, preserving folders (especially `.github/workflows/build-apk.yml`). If the mobile site does not show folder upload, use the browser's **Desktop site** option.
3. Commit the uploaded files to the `main` branch.
4. Open the repository's **Actions** tab. Select **Build Dark Desktop Launcher APK** and tap **Run workflow** if it has not started automatically.
5. Wait for the run to finish with a green check. Open the completed run and download the artifact named `DarkDesktopLauncher-debug-apk`.
6. Extract the downloaded artifact ZIP. Install `app-debug.apk`. If Android asks, allow the browser or file manager to install unknown apps.
7. Press Home and select **Dark Desktop** as the default Home app.

This produces a debug APK for testing. The workflow does not sign a Play Store release. The launcher only hides apps inside its own app drawer; it cannot silently disable arbitrary Android system packages.
