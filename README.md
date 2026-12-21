# Luma for Android

**[Download Luma 1.3.0 APK](https://github.com/printmarks0104-beep/Luma-Releases/raw/refs/heads/main/apk/Luma-1.3.0.apk)** · 10.5 MiB · Android 8.0+ · Phones and Android TV

Developed by MJ Ranuda · PrintMarks

[Release notes](notes/1.3.0.md) · [APK checksum](checksums/Luma-1.3.0.apk.sha256) · [Release history](https://github.com/printmarks0104-beep/Luma-Releases/releases)

## Install

1. Open the APK link on your Android device and download the file.
2. Open the downloaded APK and follow Android’s installation prompts.
3. Open **Settings → Theme** in Luma to choose your preferred appearance.

**Previous QA users** need a one-time reinstall because the public signing key is different. Record favorites and save playlist links first. Removing the QA app erases local data, including history. Public builds will use the same release key for future updates.

GitHub’s automatic ZIP and tar.gz archives are repository snapshots. Choose the **.apk** file to install Luma.

## Verify the download

In PowerShell, run this command in your download folder and compare the result with the [published checksum](checksums/Luma-1.3.0.apk.sha256).

```powershell
(Get-FileHash -Algorithm SHA256 .\Luma-1.3.0.apk).Hash
```

| Build information | Value |
| --- | --- |
| Application ID | `ph.printmarks.luma` |
| Version | 1.3.0 (4) |
| APK size | 10,976,159 bytes |
| Release certificate SHA-256 | `bcdcf65d7bb363f483ad5f10a4cd2f140fe0fc0062eca54f9325971604a28604` |

If the file hash differs, discard the download. The certificate fingerprint identifies the signer and differs from the APK checksum.

## Build history

| Version | Channel | Details |
| --- | --- | --- |
| 1.3.0 | Public | [First release signed with the long-term key](notes/1.3.0.md) |
| 1.3.0 QA | Superseded test build | [Historical record](notes/1.3.0-QA.md) |

Streaming availability varies by publisher and region. The source project and signing credentials are kept separately.
