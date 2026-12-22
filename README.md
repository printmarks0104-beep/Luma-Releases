# MovieHub for Android

**[Download MovieHub 2.1.1 APK](https://github.com/printmarks0104-beep/Luma-Releases/raw/refs/heads/main/apk/MovieHub-2.1.1.apk)** · 10.7 MiB · Android 8.0 or later

Developed by MJ Ranuda · PrintMarks

Tap **Full** or the fullscreen icon to watch in landscape with Auto-rotate off. Press **Back** once to restore the previous orientation. Direct videos have **Fit** and **Fill** under Player options.

MovieHub is the new name for Luma. Open **MaxStream → AI drama** to choose a series and an episode. Dailymotion opens inside MovieHub. Tap Play on its watch page if needed.

[Release notes](notes/2.1.1.md) · [APK checksum](checksums/MovieHub-2.1.1.apk.sha256)

## Install or update

1. Download the APK using the link above.
2. Open the file and follow Android’s installation prompts. Select **Update** if you have an earlier public MovieHub or Luma build.
3. Look for **MovieHub** on your home screen. Your theme, favorites and history stay with the same Android package during an in-place update.

Early QA versions used a different signing key. If Android reports a signature conflict, save any playlist links or favorites before removing the old app. Uninstalling clears local app data.

## Verify the APK

Compare the file hash with the [published checksum](checksums/MovieHub-2.1.1.apk.sha256). In PowerShell, run this command from the download folder.

~~~powershell
(Get-FileHash -Algorithm SHA256 .\MovieHub-2.1.1.apk).Hash
~~~

| Build information | Value |
| --- | --- |
| Application ID | `ph.printmarks.luma` |
| Version | 2.1.1 (12) |
| APK size | 11,231,101 bytes |
| Signing certificate SHA-256 | `bcdcf65d7bb363f483ad5f10a4cd2f140fe0fc0062eca54f9325971604a28604` |

## Build history

| Version | Details |
| --- | --- |
| 2.1.1 | [Landscape fullscreen with Auto-rotate off](notes/2.1.1.md) |
| 2.1.0 | [MovieHub and Dailymotion series](notes/2.1.0.md) |
| 1.3.0 | [First Luma release with the long-term key](notes/1.3.0.md) |
| 1.3.0 QA | [Historical test build](notes/1.3.0-QA.md) |

Playback and ad availability depend on the publisher, network, region and Android System WebView version. Videos are hosted by their respective providers.
