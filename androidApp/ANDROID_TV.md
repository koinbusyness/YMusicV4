# Android TV / Google TV

YMusic V4's Android build is a first-class Android TV app — it installs on a
touch-less device, appears on the leanback home, and is fully operable from a
D-pad remote at 10-foot distance. This note records what makes it a TV app and
how to sideload it (e.g. on a Chromecast with Google TV).

## What makes it a TV app

- **Leanback launcher + banner** — `AndroidManifest.xml` gives `MainActivity` the
  `android.intent.category.LEANBACK_LAUNCHER` category (beside the normal
  `LAUNCHER`) and sets `android:banner="@drawable/tv_banner"`, so the app shows on
  the Android TV / Google TV home row.
- **Installable without a touchscreen** — `touchscreen` and `software.leanback`
  are declared `required="false"`; the app runs on a device that has no touch
  hardware.
- **D-pad navigation** — every focusable control carries a visible focus
  highlight through `TvFocusIndication` (a two-tone ring sized to read from a
  couch), applied with `Modifier.focusClip` / `focusShape` / `tvFocusRing`
  (`commonUi/TvFocusIndication.kt`). TV buttons come from
  `commonUi/MaterialButtons.kt`, never raw `androidx.compose.material3` (those
  draw no ring on a TV). Focus order, list auto-scroll to the focused item and
  "load more" focus handling are managed by `ListKeyboardNavigation.kt` and
  `LoadMoreFocus.kt`. TV mode is detected via `UiModeManager`
  (`AndroidInputMode.isTelevision`).
- **TV remote media keys** — `PlaybackService.onMediaButtonEvent` handles
  play/pause (`KEYCODE_MEDIA_PLAY_PAUSE` / `HEADSETHOOK`) and the media3
  `MediaSession` + manifest `MediaButtonReceiver` route next/previous, so the
  remote's transport buttons control playback.
- **TV sign-in and "Play on TV"** — the ymusic account signs in by QR on TV
  (`AccountLink.kt` / `YmusicQrSignIn.kt`), and the device can be the target of
  remote play from a phone or computer (`:remote-play`, `RemotePlayMode.kt`).

## Build

The APK is built by the project's own release workflow (`.github/workflows/
release.yml`), which produces one APK per ABI. For a Chromecast with Google TV
(4K, arm64) the artifact is `YMusic-<version>-android-arm64.apk`. Off a release
tag the build is debug-signed — installable for sideload testing, not for
distribution.

## Sideload onto a Chromecast with Google TV

1. On the device: Settings → System → About → tap "Android TV OS build" 7× to
   unlock Developer options, then Settings → System → Developer options → enable
   **USB debugging** and **ADB debugging over network**. Note the device IP
   (Settings → Network).
2. From a computer with `adb`:
   ```
   adb connect <device-ip>:5555
   adb install -r YMusic-<version>-android-arm64.apk
   ```
3. Launch it from the Google TV "Apps" row (the banner appears there), or:
   ```
   adb shell monkey -p io.ymusic.android -c android.intent.category.LEANBACK_LAUNCHER 1
   ```

## Verified

Checked end to end on an Android 14 Google TV x86 emulator (no touch, D-pad
only): launches from the leanback launcher, D-pad moves focus across the Discover
tabs, content grid, playlist and player with a visible focus ring, a track plays
(YouTube stream resolved, media3 session reports `PLAYING`), and the media
session advances on the next key. Physical arm64 hardware (the Chromecast itself)
is the remaining manual check.
