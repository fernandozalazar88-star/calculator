# Calculator

An Android calculator that unfolds from basic into a scientific tool
(WebView). Version 1.1. Works fully offline.

## Features

- Memory keys: `MC`, `MR`, `M+`, `M−`, `ANS`
- Scientific panel: `π`, `e`, `√`, `x²`, `xʸ`, `1/x`, `x!`, parentheses,
  trig (`sin`, `cos`, `tan`) with DEG/RAD modes, `log` and `ln`
- History of last operations — tap a result to copy it
- Toggleable keypress sound and vibration
- Full keyboard support on desktop (`Enter` = `=`, `Esc` = clear,
  `S` scientific, `H` history)

## Permissions

`VIBRATE` only (key feedback).

## Tech

HTML/CSS/JS page in a native WebView shell. The source of truth is
`index.html` in this repo’s root — the build script copies it into the
app assets.

## Build

Requires JDK 17 and the Android SDK (platform 35, build-tools 35.0.0).

```sh
cd android && ./build-apk.sh
```

No Gradle and no AndroidX: Java is compiled against the Android framework
APIs only, then packaged with `aapt2` / `d8` / `apksigner`. If no local
debug keystore exists, the script generates one automatically.

Personal sideload build (debug-signed for your own devices) — not a
Play Store release.
