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
- **40 events**, mixing visual surprises, small interactive moments, absurd situations and tiny challenges. They are a surprise, so they are not listed here.
- **Synthesized sound** (optional, with its own volume control). Nothing plays after an event ends.
- **The whole screen is the stage**, and only the little objects are touchable. Everything else on your screen keeps working normally.
- **Always in your control:** pause, resume and stop at any time, choose how often boxes arrive, and set quiet hours.
- **Private:** no account, no network access, no telemetry. See [docs/PRIVACY.md](docs/PRIVACY.md).

## Downloads

Get the files from the [latest release](../../releases/latest).

| Platform | File | Version | Notes |
|---|---|---|---|
| Windows 10/11 (64-bit) | `GizeBox-1.2.0-windows-x64.msi` | 1.2.0 (build 5) | **Latest.** Per-user installer, no administrator rights needed. All 200 events. **Not code-signed.** |
| Windows 10/11 (64-bit) | `GizeBox-1.2.0-windows-x64-portable.zip` | 1.2.0 (build 5) | Portable alternative: unzip and run `gizebox.exe`; no installer or uninstaller. **Not code-signed.** |
| Android 8.0+ | *1.2.0 coming* | – | The 1.2.0 Android build will be published once it is signed with GizeBox's permanent release key. The older `GizeBox-1.1.1-rc-debugsigned.apk` remains on the [v1.1.1 release](../../releases/tag/v1.1.1) as a **debug-signed test build**, not the official Android app. |

GizeBox is also listed, with the same files, on [gizeverse.com](https://gizeverse.com/en/products/gizebox).

SHA-256 checksums are in [CHECKSUMS.md](CHECKSUMS.md) and in the release assets (`SHA256SUMS.txt`).

> **Honest status.** These are test builds shared for personal use. The Windows installer is unsigned, so Windows SmartScreen will warn. The Android APK is signed with Android's *debug* key, not a production key, and is not a Play Store build. See [docs/INSTALL.md](docs/INSTALL.md).

## Install in short

- **Windows:** download the MSI, check the checksum, double-click it. If SmartScreen appears, choose *More info* then *Run anyway*. GizeBox lives in the system tray; its startup option is off unless you turn it on.
- **Android:** download the APK, allow *install unknown apps* for your browser or file manager, and install it. Android or Google Play Protect may warn about an unrecognised developer.

Details: [docs/INSTALL.md](docs/INSTALL.md).

## Android: background operation (optional, off by default)

By default GizeBox on Android works while its app is open. In *Settings → Background operation* you can switch on background operation so boxes can arrive over other apps even after you close the GizeBox screen.

This is real Android functionality, not a fake timer: a foreground service keeps GizeBox scheduling, with a **permanent, visible notification** (with Pause and Stop buttons), and boxes are drawn with Android's "Display over other apps" permission. Touches outside GizeBox's own little objects go straight to the app underneath.

What it needs, what it does not do, and where it can fail (force stop, some phone makers' battery managers, lock screen, certain system screens): [docs/ANDROID_BACKGROUND.md](docs/ANDROID_BACKGROUND.md).

## What was tested

- **Windows:** the owner tested the Windows build on a real PC.
- **Android 1.1.1 background operation:** verified on **Android emulators** (Android 17 / API 37 on host GPU and software GL; earlier builds also API 34-36), with real screenshots of a box over another app after the GizeBox screen was closed. A report from a real phone said 1.1.0 did not reliably show boxes; **that failure could not be reproduced on an emulator**, so 1.1.1 adds a render watchdog and a Diagnostics screen. It has **not** been tested on a physical Android phone by the maintainers yet, and not on Android 13 or older, or on phones with manufacturer-specific battery managers. See [docs/ANDROID_BACKGROUND.md](docs/ANDROID_BACKGROUND.md) for the exact list.

## Release history

See [docs/RELEASES.md](docs/RELEASES.md).

## License and source

No open-source license has been selected for GizeBox, and the source code is not published in this repository. Only the downloadable builds and public documentation are provided here, for personal use. If that changes, it will be announced in the release notes.
