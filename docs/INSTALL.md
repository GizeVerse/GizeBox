# Installing GizeBox

Download the files from the [latest release](../../../releases/latest) and check them against [../CHECKSUMS.md](../CHECKSUMS.md) first.

## Check the download (recommended)

PowerShell:

```powershell
Get-FileHash .\GizeBox-1.0.1-x64.msi -Algorithm SHA256
Get-FileHash .\GizeBox-1.1.0-rc-debugsigned.apk -Algorithm SHA256
```

Command prompt: `certutil -hashfile <file> SHA256`. The result must equal the value in `CHECKSUMS.md`.

## Windows 10/11 (64-bit)

1. Double-click `GizeBox-1.0.1-x64.msi`. It is a **per-user** installer: it installs for the current user under `%LOCALAPPDATA%\Programs\GizeBox` and adds a Start menu shortcut, and is designed not to need administrator rights. (Install, upgrade and uninstall were tested from an administrator session; a plain non-administrator install has not been tested yet.)
2. The installer is **not code-signed**, so Windows SmartScreen may show "Windows protected your PC". Choose *More info*, then *Run anyway*, if you trust this download.
3. Start GizeBox from the Start menu. It runs in the system tray (you may need to open the hidden icons area). Tray menu: show a box now, pause/resume, settings, quit.
4. "Start with Windows" is **off** unless you turn it on in Settings. If you turn it on, the uninstaller removes it again.
5. Upgrading: running a newer MSI upgrades in place and keeps your settings. Uninstall: *Settings → Apps*. Your settings folder (`%APPDATA%\GizeVerse\GizeBox`) is kept on purpose; delete it by hand if you want it gone.

On Windows, boxes and events use a transparent, always-on-top window that covers one monitor's usable area and is hidden when idle. Everything outside the little objects is click-through. It never takes keyboard focus.

## Android 8.0 or newer

1. Download `GizeBox-1.1.0-rc-debugsigned.apk` on the phone (or copy it there).
2. Open it. Android asks you to allow *Install unknown apps* for the app you opened it from (your browser or file manager). Allow it for this install.
3. Google Play Protect or the installer may warn that the developer is unrecognised. That is because this is a **debug-signed test build**, not a Play Store release. Choose to install anyway if you trust the download.
4. Open GizeBox and follow the short first-run screens.
5. **Updating from an earlier GizeBox test build** works as a normal update (same signing certificate), and keeps your settings.

### About the signing certificate

The APK is signed with Android's standard **debug** certificate (`CN=Android Debug`, SHA-256 `162fffa6298efb7c668a7b4f41ae87720c90caa383b460449737e53dadcd53a1`). It is meant for personal testing. A future production-signed build will use a different certificate, so Android will not install it over this one: you would have to uninstall this test build first, which removes its data.

### Optional: background operation

Off by default. See [ANDROID_BACKGROUND.md](ANDROID_BACKGROUND.md) for the permissions it asks for and how to turn it off again.

## Uninstall

- **Windows:** *Settings → Apps → GizeBox → Uninstall*.
- **Android:** if background operation is on, switch it off first (or tap *Stop* in its notification), then uninstall like any app.
