# Build the APK with GitHub (no Android Studio)

1. On github.com create a new repository named `mahtab-app` (Public or Private).
2. Click Add file > Upload files. Unzip mahtab-android.zip on your device first, then drag in EVERYTHING inside the folder, including the hidden `.github` folder (if your file manager hides it, zip-upload is not possible; use GitHub's "Add file > Create new file", name it `.github/workflows/build-apk.yml` and paste the file's text instead). Commit.
3. Open the Actions tab. If asked, click "I understand my workflows, enable them".
4. Pick "Build Android APK" > Run workflow. It takes about 5 to 10 minutes.
5. Open the finished run, scroll to Artifacts, download `mahtab-debug-apk`, unzip it to get `app-debug.apk`.
6. Send the APK to your phone, allow "install unknown apps" for your file manager or browser, and install.

This is a TEST APK. For Google Play you need a signed release AAB (needs a keystore). Tell me when you get there and I will add that step.
Note: this workflow was written without being run, so if a step fails, copy the red error text to me and I will fix it.
