# Checksums (SHA-256)

Latest release: **v1.2.0 (build 5)**, for Windows and Android. Verify a download with `Get-FileHash <file> -Algorithm SHA256` (PowerShell) or `certutil -hashfile <file> SHA256`.

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `GizeBox-1.2.0-windows-x64.msi` (Windows installer, unsigned) | 52,142,316 | `6b6ab5c48173b2b6eef7620f4921fb35ccbdf8256f75d16aac9c3c91aa438d91` |
| `GizeBox-1.2.0-windows-x64-portable.zip` (Windows portable, unsigned) | 57,512,805 | `b278a54afc3dc3dd657474a40e09e14801e1caadc0418ee10ec72dcb78f2c9de` |
| `GizeBox-1.2.0.apk` (Android 8.0+, release-signed) | 183,502,420 | `ed17a0d084f5d540e9792300a12d237dff46b572cf09b95e9aa828eb073190f0` |

The Android APK is signed with GizeBox's permanent release key: signer `CN=GizeBox, OU=GizeVerse, O=GizeVerse`, certificate SHA-256 `791623c12b71081635e51b72c1307cd67e59511bb4b6bacc7c4818d38b934231`. Check it with `apksigner verify --print-certs GizeBox-1.2.0.apk`.

The same hashes are attached to the release as `SHA256SUMS.txt`. Checksums of older builds are in each older release's own `SHA256SUMS.txt`.
