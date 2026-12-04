# Release history

## v1.2.0 (build 5) — the complete 200-event collection, Windows and Android

| Platform | File | Version |
|---|---|---|
| Windows 10/11 x64 | `GizeBox-1.2.0-windows-x64.msi` (installer) and `GizeBox-1.2.0-windows-x64-portable.zip` (portable) | **1.2.0 (build 5)** |
| Android 8.0+ | `GizeBox-1.2.0.apk` (universal) | **1.2.0 (build 5)** |

- 200 events: 40 new ones, 23 of them playful takes on recognisable things (no brand or person names), four new character voices.
- Quality fixes across the collection, better layouts in small windows, and a fix for a crash while quitting on Windows.
- Android: a *Floating box* card on the home screen to start, pause and stop boxes over other apps.
- **First Android build signed with GizeBox's permanent release key.** The earlier Android test builds below were debug-signed and are superseded: uninstall them before installing 1.2.0 (this erases their data). The Windows installer is still not code-signed.
- Full notes: the [v1.2.0 release](../../../releases/tag/v1.2.0).

## v1.1.1 — Android background reliability

| Platform | File | Version |
|---|---|---|
| Android 8.0+ | `GizeBox-1.1.1-rc-debugsigned.apk` | **1.1.1 (build 4)** |
| Windows | unchanged, see v1.1.0 | 1.0.1 |

- Fixes for reports that boxes did not reliably appear over other apps when the GizeBox screen was closed. Not reproduced on emulators, so this is a hardening release: the overlay now counts as shown only after Flutter really drew a frame (plus a transparency check), a watchdog retries with the other render mode and then abandons a stuck box so the scheduler never wedges, a fresh view is used for every box, and errors are logged instead of swallowed.
- "A box has arrived" notifications are never planned while background operation owns scheduling.
- New *Settings → Background operation → Diagnostics*: health lines, **Show a test box now**, **Copy log**.
- Debug-signed, same certificate as 1.1.0 (updates it in place).

## v1.1.0 — Android background operation

Published builds:

| Platform | File | Version |
|---|---|---|
| Windows 10/11 x64 | `GizeBox-1.0.1-x64.msi` | **1.0.1 (unchanged)** |
| Android 8.0+ | `GizeBox-1.1.0-rc-debugsigned.apk` | **1.1.0 (build 3)** |

- **Android: optional background operation** (off by default). A foreground service with a permanent notification (Pause/Resume, Stop), boxes and events drawn over other apps with the *Display over other apps* permission, optional start after reboot, and clear permission explanations. See [ANDROID_BACKGROUND.md](ANDROID_BACKGROUND.md).
- The release is tagged v1.1.0 because of the Android feature. **The Windows installer is the same 1.0.1 build** as before; it does not contain the new Android feature (Windows needs none of it).
- The Android APK is a **debug-signed** test build (same certificate as earlier test builds, so it updates them in place).

## 1.0.1 (build 2) — earlier test builds, not published before this repository

- **Full-screen stage.** Boxes and events use the whole available screen instead of a small card; on Windows everything outside the objects is click-through; on Android the objects float over the app screen.
- **The box enters through a random screen edge**, stops at a random place and leaves through an edge when rejected or ignored; it can be dragged anywhere.
- **Twenty new events** (40 in total) and 231 new synthesized sounds.

## 1.0.0 — first test builds, not published

The first Windows installer and Android APK: the box with several personalities, 20 events, scheduler, tray app on Windows, in-app experience on Android.
