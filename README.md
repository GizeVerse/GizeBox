# GizeBox

**A strange little box that occasionally shows up on your screen.**

GizeBox is a small, unpredictable source of entertainment from [GizeVerse](https://github.com/GizeVerse). While you work, browse or use your phone, a little box slides in from the edge of the screen. You can open it, drag it somewhere else, reject it, or ignore it. Opening it starts one random event: a short animation, a tiny character, a funny situation, sometimes something to play with, sometimes nothing makes sense at all.

You never have to open a box. Everything leaves again, and you stay in control.

| Box over another app (Android) | Settings: background operation | An event over another app |
|---|---|---|
| ![A box over another app](assets/screenshots/box-over-app.png) | ![Background operation settings](assets/screenshots/background-settings.png) | ![An event over another app](assets/screenshots/event-over-app.png) |

*Screenshots are from an Android emulator.*

## Features

- **An unexpected box.** It arrives from a random screen edge, stops in a random place, waits, and leaves through an edge if you ignore or reject it. It has several personalities (shy, impatient, sleepy, stubborn, show-off, broken and more).
- **200 events**, mixing visual surprises, small interactive moments, absurd situations, character scenes and a few boss encounters. They are a surprise, so they are not listed here.
- **Synthesized sound** (optional, with its own volume control). Nothing plays after an event ends.
- **The whole screen is the stage**, and only the little objects are touchable. Everything else on your screen keeps working normally.
- **Always in your control:** pause, resume and stop at any time, choose how often boxes arrive, and set quiet hours.
- **Private:** no account, no network access, no telemetry. See [docs/PRIVACY.md](docs/PRIVACY.md).

## Downloads

Get the files from the [latest release](../../releases/latest).

| Platform | File | Version | Notes |
|---|---|---|---|
| Windows 10/11 (64-bit) | `GizeBox-1.2.0-windows-x64.msi` | 1.2.0 (build 5) | **Recommended.** Per-user installer, no administrator rights needed. **Not code-signed.** |
| Windows 10/11 (64-bit) | `GizeBox-1.2.0-windows-x64-portable.zip` | 1.2.0 (build 5) | Portable alternative: unzip and run `gizebox.exe`; no installer or uninstaller. **Not code-signed.** |
| Android 8.0+ | `GizeBox-1.2.0.apk` | 1.2.0 (build 5) | Universal APK (arm64, 32-bit ARM, x86_64), package `com.gizeverse.gizebox`. **Signed with GizeBox's permanent release key.** |

GizeBox is also listed, with the same files, on [gizeverse.com](https://gizeverse.com/en/products/gizebox).

SHA-256 checksums are in [CHECKSUMS.md](CHECKSUMS.md) and in the release assets (`SHA256SUMS.txt`).

> **Honest status.** The Windows installer is not code-signed, so Windows SmartScreen will warn. The Android APK is signed with GizeBox's permanent release key but is not on Google Play, so you install it yourself. The Android app was tested on an Android emulator, not yet on a physical phone. See [docs/INSTALL.md](docs/INSTALL.md).
>
> **Upgrading on Android from an earlier test APK** (1.1.0, 1.1.1 or any `rc-debugsigned` file): those used a different, temporary key, so **uninstall the old GizeBox first**. This erases its data on that phone. Later updates install over 1.2.0 normally.

## Install in short

- **Windows:** download the MSI, check the checksum, double-click it. If SmartScreen appears, choose *More info* then *Run anyway*. GizeBox lives in the system tray; its startup option is off unless you turn it on.
- **Android:** download the APK, allow *install unknown apps* for your browser or file manager, and install it. Google Play Protect may ask you to confirm, because GizeBox is not on Google Play. For boxes over other apps, tap **Start floating box** on the home screen and allow notifications and *Display over other apps*.

Details: [docs/INSTALL.md](docs/INSTALL.md).

## Android: background operation (optional, off by default)

By default GizeBox on Android works while its app is open. The **Floating box** card on the home screen (or *Settings → Background operation*) switches on background operation, so boxes can arrive over other apps even after you close the GizeBox screen. It explains what it does first and then uses Android's own permission screens.

This is real Android functionality, not a fake timer: a foreground service keeps GizeBox scheduling, with a **permanent, visible notification** (with Pause and Stop buttons), and boxes are drawn with Android's "Display over other apps" permission. Touches outside GizeBox's own little objects go straight to the app underneath.

What it needs, what it does not do, and where it can fail (force stop, some phone makers' battery managers, lock screen, certain system screens): [docs/ANDROID_BACKGROUND.md](docs/ANDROID_BACKGROUND.md).

## What was tested

- **Automated (1.2.0 source):** 43,829 tests passed, 0 failed; static analysis clean.
- **Windows 1.2.0:** the program inside the MSI was run on Windows 11 x64: events played start to finish and the app quit cleanly (exit code 0, no crash record). A full MSI install on a separate machine and the upgrade from 1.0.1 were not tried.
- **Android 1.2.0:** this exact signed APK was checked (signature, package, version, processor types) and run on an **Android emulator** (Android 15): install, the floating box permission flow, a box and an event over another app, and *Stop* from the notification. Earlier builds of the same code were also checked on emulators for rotation, lock/unlock and permission revocation. **Not yet tested on a physical phone**, or on phones with manufacturer-specific battery managers.

## Release history

See [docs/RELEASES.md](docs/RELEASES.md).

## License and source

No open-source license has been selected for GizeBox, and the source code is not published in this repository. Only the downloadable builds and public documentation are provided here, for personal use. If that changes, it will be announced in the release notes.
