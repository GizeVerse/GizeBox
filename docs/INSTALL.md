# Installing GizeBox

Download the files from the [latest release](../../../releases/latest) (or from [gizeverse.com](https://gizeverse.com/en/products/gizebox)) and check them against [../CHECKSUMS.md](../CHECKSUMS.md) first.

## Check the download (recommended)

PowerShell:

```powershell
Get-FileHash .\GizeBox-1.2.0-windows-x64.msi -Algorithm SHA256
Get-FileHash .\GizeBox-1.2.0.apk -Algorithm SHA256
```

Command prompt: `certutil -hashfile <file> SHA256`. The result must equal the value in `CHECKSUMS.md`.

## Windows 10/11 (64-bit)

1. If an older GizeBox is running, quit it from its tray icon (*Quit*).
2. Double-click `GizeBox-1.2.0-windows-x64.msi`. It is a **per-user** installer: it installs for the current user under `%LOCALAPPDATA%\Programs\GizeBox`, adds a Start menu shortcut, and does not need administrator rights.
3. The installer is **not code-signed**, so Windows SmartScreen may show "Windows protected your PC". Choose *More info*, then *Run anyway*, if you trust this download.
4. Start GizeBox from the Start menu. It runs in the system tray (you may need to open the hidden icons area). Tray menu: show a box now, pause/resume, settings, quit.
5. "Start with Windows" is **off** unless you turn it on in Settings. If you turn it on, the uninstaller removes it again.
6. Upgrading: running a newer MSI replaces the older version and keeps your settings and collection in `%APPDATA%\GizeVerse\GizeBox`. (The upgrade from 1.0.1 to 1.2.0 is designed in but was not tried on a test machine.)

**Portable alternative:** `GizeBox-1.2.0-windows-x64-portable.zip` contains the same program without an installer. Unzip it anywhere and run `gizebox.exe`. It has no Start menu entry and no uninstaller; delete the folder to remove it.

On Windows, boxes and events use a transparent, always-on-top window that covers one monitor's usable area and is hidden when idle. Everything outside the little objects is click-through. It never takes keyboard focus.

## Android 8.0 or newer

> **Installed an earlier GizeBox test APK** (1.1.0, 1.1.1 or any file named `rc-debugsigned`)? Those were signed with a temporary test key, so Android cannot update them to 1.2.0. **Uninstall the old GizeBox first.** This erases its data on that phone (settings and the Cabinet of Curiosities). It is a one-time step: later updates install over 1.2.0 normally.

1. Download `GizeBox-1.2.0.apk` on the phone (or copy it there).
2. Open it. Android asks you to allow *Install unknown apps* for the app you opened it from (your browser or file manager). Allow it for this install.
3. GizeBox is not on Google Play, so Google Play Protect may ask you to confirm. Choose to install if you trust the download.
4. Open GizeBox and follow the short first-run screens. Boxes now arrive while GizeBox is open.

### The floating box (boxes over your other apps)

Optional and off until you start it:

1. On GizeBox's home screen, find the **Floating box** card and tap **Start floating box**.
2. Read the explanation and tap **Continue**.
3. Allow notifications. A permanent notification shows that GizeBox is running, with *Pause* and *Stop*.
4. Android opens its **Display over other apps** screen. Switch GizeBox on, then go back.
5. The card says **Floating box: on**. Go to your home screen or another app; boxes can now arrive over it. *Give me a box now* sends one right away.

Pause or stop it from the card or the notification. Turning off *Display over other apps* stops it as well. Force stop and some phone makers' battery savers end it; start it again from the card. It does not start by itself after a reboot unless you switch that on in GizeBox's Settings. Details: [ANDROID_BACKGROUND.md](ANDROID_BACKGROUND.md).

### About the signing certificate

The APK is signed with GizeBox's permanent release key (`CN=GizeBox, OU=GizeVerse, O=GizeVerse`, certificate SHA-256 `791623c12b71081635e51b72c1307cd67e59511bb4b6bacc7c4818d38b934231`). Every future GizeBox update for Android will be signed with the same key and will install over 1.2.0.

## Uninstall

- **Windows:** *Settings → Apps → Installed apps → GizeBox → Uninstall*. Your settings folder (`%APPDATA%\GizeVerse\GizeBox`) is kept on purpose; delete it by hand if you want it gone.
- **Android:** if the floating box is on, tap *Stop* (card or notification) first, then uninstall like any app.
