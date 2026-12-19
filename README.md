# Ever Platform — Release channel

This public repo is only a distribution channel for **Ever Platform**, a local-first field
work-order app. It holds:

- `latest.json` — the version manifest the app reads on startup
  (`versionCode`, `versionName`, `apkUrl`, `size`, `sha256`, `notes`, `publishedAt`)
- one GitHub Release per version, with the APK attached

The application source code lives in a separate private repository.

The app compares `versionCode` in `latest.json` with its own; if the manifest is newer it offers
to download the APK and hands it to the Android system installer (the user still confirms).
`sha256` is verified before installing.
