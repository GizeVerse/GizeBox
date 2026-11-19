# Android background operation

*Version 1.1.0 (build 3). Optional, **off by default**.*

Without it, GizeBox on Android works while its app is open, exactly as in 1.0.1. With it on, GizeBox keeps scheduling after you close the app, and its box and events can appear **over other apps**, where you can move, open and dismiss them without reopening GizeBox.

## How it works (plain language)

- A **foreground service** keeps GizeBox alive. Android requires it to show a **permanent notification**; GizeBox's notification says what is happening and has **Pause/Resume** and **Stop** buttons. You cannot hide it, and GizeBox does not try to.
- When a box or event is on screen, GizeBox draws a transparent layer over other apps using Android's *Display over other apps* permission. When nothing is on screen the layer is removed and GizeBox is idle.
- Only the small GizeBox objects are touchable. Touches anywhere else pass through to the app underneath. Small invisible touch areas sit exactly over the objects and are removed when the objects go away.
- Turning it off (the switch, or *Stop* in the notification) ends the service, removes every overlay window and stops scheduling.

## What it asks for, and why

| Permission | Why | When it is requested |
|---|---|---|
| **Display over other apps** (`SYSTEM_ALERT_WINDOW`) | Lets GizeBox draw its box and events over other apps. Required for this feature. | You are shown an explanation first, then taken to Android's own permission screen. Nothing is requested until you switch the feature on. |
| **Foreground service** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`) | Keeps GizeBox running after you close the app, with the visible notification. | Declared, not a runtime prompt. Started only when you switch the feature on (or at boot if you enabled autostart). |
| **Notifications** (`POST_NOTIFICATIONS`, Android 13+) | To show the permanent notification and its controls. | Asked after an explanation when you switch the feature on. If you decline, GizeBox still runs (the service is visible in your phone's Active apps list) and says so. |
| **Receive boot completed** (`RECEIVE_BOOT_COMPLETED`) | Optional *Start automatically after restart*, **off by default**. | Used only if both background operation and autostart are on and the overlay permission is still granted; otherwise it does nothing. |

GizeBox does **not** use an accessibility service, does not request the internet permission, does not read your screen, and never asks to be exempt from battery optimisation.

## Controls

In *Settings → Background operation*: the on/off switch, a status line (Running, Paused, Needs overlay permission, Stopped), Pause/Resume, Stop, *Start automatically after restart*, and shortcuts to the system battery and overlay screens. Reopening GizeBox while the service runs shows the correct status and never starts a second one.

## Supported versions

- App: Android 8.0 or newer. Target SDK 36.
- Background operation was exercised on **Android emulators**: API 35 (Android 15) in depth, and the key flows (start from the settings screen, overlay appears over another app, reboot with autostart) on API 34 (Android 14) and API 36 (Android 16).
- **Not tested:** any physical phone, Android 13 and older, Android 17, manufacturer-modified Android, TalkBack, long Doze periods.

## Known limitations (please read)

- **Force stop kills it.** If you force-stop GizeBox in Android's settings, everything ends and Android does not restart it. That is an Android rule. Open GizeBox and switch it on again.
- **Phone makers can stop background apps.** Xiaomi, Huawei, Samsung, OnePlus and others may stop or restrict apps to save battery. If boxes stop arriving, allow GizeBox to run in the background in your battery or autostart settings. GizeBox cannot override this.
- **Some screens hide overlays.** Android lets apps hide other apps' overlays; Android's own Settings app does, so a box that arrives there is not drawn. Overlays are also not drawn over the lock screen, and scheduling pauses while the screen is off or locked.
- **Overlay opacity.** On Android 12 and newer the overlay layer is drawn at about 80% opacity, because Android blocks touches that pass through a more opaque overlay.
- **Permission screen.** On Android 14 and newer, the system's *Display over other apps* screen opens on the full app list; tap GizeBox in it.
- **Own screens.** A box can draw over GizeBox's own settings screen while the service is running.
- **Rotation.** One rotation glitch was seen once in testing (a stale overlay size right after rotating mid-box, which healed itself within seconds). It was not reproduced in four further tries.
- **Autostart switch.** The *Start automatically after restart* switch keeps its position when background operation is off; it only has an effect when background operation is on.
- **Battery and CPU.** On an emulator with software graphics, idle GizeBox used 0% CPU and about 80–95 MB, and a box on screen used a lot of CPU for as long as it was animating. Emulator numbers are not representative of a phone. Real battery impact has not been measured.

## How it was verified

An independent check on the exact release APK (API 35 emulator) covered: upgrade over the previous version keeping data and signature; first launch with nothing running; the full enable flow; the foreground service and notification; closing the app; a box arriving over Chrome while the app was closed; dragging a box; opening an event over another app; touches outside the objects reaching the app beneath; Pause, Resume and Stop; no duplicate services or windows after repeated toggling; reopening the app reconnecting to the running service; overlay permission revoked while running; notification permission denied; reboot with autostart on (starts) and off (does not start); screen off and on; and force stop. No crash or "not responding" dialog attributable to GizeBox was found in the retained logs.

Some steps used the emulator's developer tooling (for example granting the overlay permission, closing the app task, shortening the interval for a stress run). Physical-device testing has not been done.

## Diagnostics (1.1.1)

*Settings → Background operation → Diagnostics* shows whether the service is running, whether the overlay engine is ready, when the last frame was drawn and any last error. **Show a test box now** sends a box through the real service and overlay path and reports whether it was drawn. **Copy log** copies a short, bounded log (kept only on the phone; no network, no account data) so it can be shared if boxes still do not appear. The log records service start and stop, overlay attach and first frame, watchdog actions, and why the previous process ended.

Phone makers' battery features (for example Samsung's sleeping apps and background usage limits) can still stop background apps; if boxes stop appearing, check those settings. This has not been tested on a Samsung phone.
