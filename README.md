# Tiff's School Helper — update channel

Public distribution point for the app's in-app updater. Holds:

- `version.json` — the latest version number + download link (the app checks this on launch).
- `TiffsSchoolHelper.apk` — the latest build.

The app source is private; only the built APK + version file live here so installed
copies can offer a one-tap update. No personal data is stored in the app or here.

To publish a new version: bump `version.json`'s `version`, replace the APK, push.
