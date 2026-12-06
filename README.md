# mna-app-feed

Public download feed for the Android apps. Release assets only, no source.

One fixed tag per app, and the asset names never change, so the download URL a
phone checks stays the same for every version:

| app | tag | files |
| --- | --- | --- |
| Qattar | `qattar` | `Qattar.apk`, `Qattar.json` |
| Tarbiya | `tarbiya` | `Tarbiya.apk` |

`<app>.json` is the update manifest the app reads on start:

```json
{"versionCode":7,"versionName":"1.6","apk":"https://github.com/mohamedahmedroyal/mna-app-feed/releases/download/qattar/Qattar.apk","sha256":"...","notes":""}
```

The app compares `versionCode` with its own, downloads `apk` when it is newer,
checks the file against `sha256`, and hands it to the system installer. Android
refuses the install unless the APK is signed with the same key as the installed
app, so a build signed by any other key cannot replace it.

Tarbiya has no manifest yet, only `Tarbiya.apk`: its in-app updater is not
written, so there is nothing for it to read. Its builds are signed by the other
Instinct and uploaded here, not built by this repo.

Every app is licence-locked: the APK is free to download, the licence key is
what lets it run.

Assets are replaced on every build with the same file names, so no old version
is ever served under these URLs.
