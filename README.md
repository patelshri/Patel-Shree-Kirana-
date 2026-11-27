# Patel Shree Kirana Android project

This is an Android WebView starter project for the shop app. It includes product records, carton/loose purchase entries, retail/wholesale sales, supplier list, local storage and JSON backup.

## Build APK on GitHub
1. Upload the contents of this folder to the root of a GitHub repository (do not upload this ZIP as a single file).
2. Make sure `.github/workflows/build-apk.yml` is included.
3. Open the repository's Actions tab.
4. Run **Build Patel Shree Kirana APK** (or let the first push trigger it).
5. Download artifact `Patel-Shree-Kirana-debug-APK`; extract `app-debug.apk` and install it on Android.

This produces a debug APK, not a Play Store release. Data is stored on this phone; use the in-app JSON backup.
