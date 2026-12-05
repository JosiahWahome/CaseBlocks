# CaseBlocks for Android
1. Open this folder in Android Studio (Koala or newer). Let it sync; it will use Gradle 8.7.
2. Run on a device or emulator (Android 8.0+). Build > Build APK(s) for a debug APK.
The app is a WebView shell around app/src/main/assets/index.html (the full CaseBlocks page).
Progress is saved on the device. A daily 6 pm practice reminder is scheduled on each launch.
To update content, replace assets/index.html.

## Get an APK without installing Android Studio
Push this folder to a new GitHub repository. The workflow in .github/workflows/apk.yml builds the app;
open the Actions tab, pick the latest run, and download the CaseBlocks (it contains CaseBlocks.apk) artifact.
Install it by allowing "install unknown apps" for your browser or file manager.
