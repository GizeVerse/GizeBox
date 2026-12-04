# Checksums (SHA-256)

Latest release: v1.2.0 (Windows). Latest Android build: v1.1.1 (debug-signed test build; the 1.2.0 Android app is not published yet). Verify a download with `Get-FileHash <file> -Algorithm SHA256` (PowerShell) or `certutil -hashfile <file> SHA256`.

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `GizeBox-1.2.0-windows-x64.msi` (Windows, unsigned, latest) | 52,142,316 | `6b6ab5c48173b2b6eef7620f4921fb35ccbdf8256f75d16aac9c3c91aa438d91` |
| `GizeBox-1.2.0-windows-x64-portable.zip` (Windows portable, unsigned) | 57,512,805 | `b278a54afc3dc3dd657474a40e09e14801e1caadc0418ee10ec72dcb78f2c9de` |
| `GizeBox-1.0.1-x64.msi` (previous Windows build, unsigned) | 33,657,044 | `a4bd0922a2e79512202cb379fcc7cd6f0a33d4443529ee3bbf092e7175919242` |
| `GizeBox-1.1.1-rc-debugsigned.apk` (Android, debug-signed) | 97,455,515 | `04e9da426fe4368b79bc0fda321f9368a684417abd3a37c48f9c46af36075f55` |
| `GizeBox-1.1.0-rc-debugsigned.apk` (previous Android build) | 97,340,831 | `2e8243804fae46cb978e6c616bc2ff8c105733f4fcc173ce529493a861f3a4aa` |

The Android APK is signed with Android's debug certificate (SHA-256 `162fffa6298efb7c668a7b4f41ae87720c90caa383b460449737e53dadcd53a1`).
The same hashes are attached to each release as `SHA256SUMS.txt`.