# Luma for Android

**MJ Ranuda · PrintMarks**

Android 8.0 and newer · Phones and Android TV

This repository tracks Luma builds, release notes and SHA-256 checksums. For published APKs, open [Releases](https://github.com/printmarks0104-beep/Luma-Releases/releases). GitHub’s automatic source archives contain the release records. They cannot be installed on Android.

## Build history

| Version | Channel | Changes | Verification |
| --- | --- | --- | --- |
| [1.3.0](notes/1.3.0-QA.md) | Private QA | Four themes and searchable menus | [Checksum](checksums/1.3.0-QA.sha256) |

The original 1.3.0 test APK is kept in the developer’s private Google Drive. It has not been published for general download.

## Verify a download

Use the checksum linked in the build history. In Windows PowerShell, run the following from the download folder and compare the full result, ignoring letter case.

```powershell
(Get-FileHash -Algorithm SHA256 .\Luma-1.3.0-QA.apk).Hash
```

On Linux, place the APK and the matching checksum file in the same folder, then run the following command.

```sh
sha256sum -c 1.3.0-QA.sha256
```

If the checksum differs, discard the download. An in-place update also needs Android to accept the signing certificate. Uninstalling the app deletes local favorites, imported playlists and watch history.
