# mna-app-feed

Public download feed for the Android apps. Release assets only, no source.

Two kinds of release per app:

- one **moving** release, tagged with the app name (`qattar`, `tarbiya`), whose
  assets are replaced on every build, so the URL the updater polls never changes;
- one **frozen** release per version, tagged `<app>-<version>` (for example
  `tarbiya-1.1.3`), holding that exact build under the same asset name. A frozen
  release is never overwritten, so an older version stays downloadable at a URL
  that never changes again, for a fallback install.

| app | moving tag | assets | frozen tags |
| --- | --- | --- | --- |
| Qattar | `qattar` | `Qattar.apk`, `Qattar.json` | one per version, as it ships |
| Tarbiya | `tarbiya` | `Tarbiya.apk`, `Tarbiya.json` | `tarbiya-1.1.3`, `tarbiya-1.2.0` |

`<app>.json` is the update manifest the app reads on start:

```json
{"versionCode":7,"versionName":"1.2.0","apk":"https://github.com/mohamedahmedroyal/mna-app-feed/releases/download/tarbiya/Tarbiya.apk","sha256":"...","notes":""}
```

The app compares `versionCode` with its own, downloads `apk` when it is newer,
checks the file against `sha256`, and hands it to the system installer. Android
refuses the install unless the APK is signed with the same key as the installed
app, so a build signed by any other key cannot replace it. A manifest with no
`sha256` is treated as corrupt and no update is offered, so the hash in the
manifest must always be the hash of the bytes actually served.

## Replacing an asset

GitHub serves every asset as a 302 to a signed
`release-assets.githubusercontent.com` URL, so any check must follow redirects.
A bare request returns 302 with an empty body, which some tools report as a 404.

After an asset is replaced, the edge cache can keep serving the previous file for
a minute or so on the exact same URL. Both the APK and the manifest come from the
same cache, so a phone that checks during that window sees the old pair
consistently and simply gets no update; it tries again on the next launch. When
verifying a replacement, fetch with a throwaway query string first (that bypasses
the cache), then re-fetch the bare URLs until they match.

Every app is licence-locked: the APK is free to download, the licence key is
what lets it run.
