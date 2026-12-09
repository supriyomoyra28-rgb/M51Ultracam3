# M51 UltraCam v7.0 Pro Capture Suite

An Android camera app tuned for the **Samsung Galaxy M51** (Snapdragon 730G / Adreno 618 / Sony IMX682):
Jetpack Compose UI, CameraX + Camera2, an OpenGL ES 3.0 LUT viewfinder and a C++17 NDK ISP.

The buildable Android project lives in `M51UltraCam_v7.0_ProCaptureSuite_Project.zip`; GitHub Actions
unzips it and produces an installable debug APK.

## v7.0 highlights

| Feature | What it does |
|---|---|
| Persistent pro settings | Mode, engine, tune, toggles, zoom, video config and capture options survive restart |
| Pro Capture Suite | Self-timer (2–10 s), burst (3–10), intervalometer (2–30 s × 3–10), 3/5-frame HDR brackets |
| AI Director | Tappable best-mode suggestion from live ML Kit scene/face/histogram telemetry |
| Astro mode | 8 × 2 s ISO 1600 Bayer RAW frames stacked in C++17, JPEG night-stack fallback |
| HEIF output | `.heic` at ~half the size of JPEG, JPEG fallback below API 28 |
| Gallery strip + viewer | Last 8 shots inline, full-frame review with share/delete |
| Capture telemetry | Pipeline, engine, processing time and file size for every shot |
| Video | 60 fps option and an EIS on/off toggle |

Earlier rounds added the Levoy-style Bayer-domain Super-Res zoom, RAW Night Sight, RAW+/JPEG
fallbacks and a batch of camera-logic fixes — see `CHANGES.md` and `patches/`.

## Build

Push the repository and run the **Build M51 UltraCam v7.0 APK** workflow, or unzip the project and run
`gradle assembleDebug` with JDK 17, Android SDK 35, NDK 27.1.12297006 and CMake 3.22.1.

## Status

Not compiled in the authoring sandbox (no Android SDK) and not yet tested on a physical Galaxy M51.
