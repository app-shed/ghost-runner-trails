# Ghost Runner Trails

Android app for running against a previous route with GPS, audio pace updates, and downloadable OpenStreetMap trail maps.

## Install on Android

1. Open **Releases** in this repository on your phone. In the latest successful release, open **Assets** and download **GhostRunnerTrails.apk**. It requires Android 7.0 or later; this is a direct APK, not a Play Store listing.
2. Open the downloaded APK. If Android asks, briefly allow **Install unknown apps** for the browser or Files app that opened it. Tap **Install**, then turn that permission off again. If Android or a work profile blocks sideloading, don't disable those protections.
3. Open **Ghost Runner Trails** and try a demo route. Use **Import** to pick a `.gpx` or `.tcx` export from Garmin or Strava. A real race asks for location. For screen-locked tracking, grant background location if you want it; otherwise leave the app open during the race.
4. To use maps without reception, open **Offline** while online, choose **Liberty**, **Bright**, or **Dusk**, and download the area or the ghost route. Wait for completion and test the area in airplane mode before setting out. Keep the same map style selected. Do not rely on the app as your only navigation aid.

No Google Maps key or app account is needed. GPS recording and imported tracks are stored on-device; uninstalling or clearing app storage removes them. Online map use and pack downloads ask the map provider for tiles around the displayed area. Optional MapTiler topo maps need your own key and are online-only. Optional Intervals.icu imports contact that service only when you use the connection; the app uses the device's secure storage for saved API credentials. The app does not sync your saved race history to a backend.

## Source and builds

`ghost-runner-trails-v2-source.zip.b64` is a Base64-encoded ZIP containing the Expo project and dependency lockfile. The GitHub Actions workflow generates the native Android project, builds its standalone release, signs it with a stable repository key, checks the resulting APK, and publishes the APK alongside its SHA-256 checksum. For update releases, keep the same signing certificate and package ID and increase `android.versionCode` in `app.json`.

Map data: OpenStreetMap contributors. Keyless maps: [OpenFreeMap](https://openfreemap.org/) and OpenMapTiles. Offline packs are user-initiated and bounded to the provider's [offline download limits](https://openfreemap.org/tos/).
