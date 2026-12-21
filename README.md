# CMC (Control Module Center)

Downloads and updates for CMC, a control center for your Android phone and Wear OS watch.

## Download

| | File | Needs |
|---|---|---|
| **Phone app** | [cmc.apk](https://github.com/naaleeahmed/cc-releases/releases/latest/download/cmc.apk) | Android 12 or newer |
| **Watch app** | [cmc-watch.apk](https://github.com/naaleeahmed/cc-releases/releases/latest/download/cmc-watch.apk) | Wear OS 3 or newer |
| **Watch face** | [cc-face.apk](https://github.com/naaleeahmed/cc-releases/releases/latest/download/cc-face.apk) | Only for watches older than Wear OS 6 |

These links always point at the newest version. See [what changed in each version](https://github.com/naaleeahmed/cc-releases/releases).

## Install on your phone

1. Open the `cmc.apk` link above on your phone.
2. When Android asks, allow your browser to install unknown apps.
3. Tap **Install**, then open CMC.

## Install on your watch

Install the phone app first. It sends the watch app to a paired watch and keeps it updated. If you would rather install by hand, sideload `cmc-watch.apk` with `adb install cmc-watch.apk` over Wi-Fi debugging.

The watch face is built into the watch app on Wear OS 6. On older watches, install `cc-face.apk` by hand in the same way.

## Updates

CMC checks this page for new versions and offers each one in the app, so you only download it once. You can choose how updates arrive in CMC's update settings.

`cc.apk` and `cc-watch.apk` are the same apps under their old names, kept for phones still on version 0.34.
