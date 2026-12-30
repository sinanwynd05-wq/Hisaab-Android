HISAAB ANDROID APK PROJECT

This Android wrapper loads your original Hisaab Budget Tracker HTML file locally in Android WebView.
The original HTML, CSS and JavaScript are preserved in:
app/src/main/assets/index.html

BUILD FROM YOUR ANDROID PHONE USING GITHUB ACTIONS
1. Create/sign in to a GitHub account in your phone browser.
2. Create a NEW repository. A private repository is fine.
3. Upload the CONTENTS of this ZIP to the repository (including the .github folder).
4. Open the repository's Actions tab.
5. If prompted, enable GitHub Actions.
6. Select "Build Hisaab APK" and tap "Run workflow". Or push/commit to the main branch.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, find Artifacts, and download "Hisaab-Android-APK".
9. Extract the downloaded ZIP on your phone. Open app-debug.apk and approve installation if Android asks.

NOTES
- This is a DEBUG APK for personal installation/testing, not a Play Store release.
- The app does not request internet permission; the HTML is bundled inside the APK.
- Budget and expense data are stored locally by Android WebView on this device. Uninstalling or clearing app data may erase it. Keep your own backup if the records matter.
- App id: com.ch1llhub.hisaab
