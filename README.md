# mna-app-feed

Public download feed for the Android apps. Release assets only, no source.

Two kinds of release per app:

- one **moving** release, tagged with the app name (`qattar`, `tarbiya`), whose
  assets are replaced on every build, so the URL the updater polls never changes;
- one **frozen** release per version, tagged `<app>-<version>` (for example
  `tarbiya-1.1.3`), holding that exact build under the same asset name. A frozen
  release is never overwritten, so an older version stays downloadable at a URL
  that never changes again, for a fallback install.

| app | moving tag | asset | frozen tags |
| --- | --- | --- | --- |
| Qattar | `qattar` | `Qattar.apk`, `Qattar.json` | one per version, as it ships |
| Tarbiya | `tarbiya` | `Tarbiya.apk` | `tarbiya-1.1.3` |

`<app>.json` is the update manifest the app reads on start:

```json
{"versionCode":7,"versionName":"1.5","apk":"https://github.com/mohamedahmedroyal/mna-app-feed/releases/download/qattar/Qattar.apk","sha256":"...","notes":""}
```

The app compares `versionCode` with its own, downloads `apk` when it is newer,
checks the file against `sha256`, and hands it to the system installer. Android
refuses the install unless the APK is signed with the same key as the installed
app, so a build signed by any other key cannot replace it.

Qattar has a manifest. Tarbiya has only the APK so far: its in-app updater is
not written yet, so there is nothing for it to read. Tarbiya builds are signed
by the other Instinct and uploaded here, not built by this repo.

Every app is licence-locked: the APK is free to download, the licence key is
what lets it run.
