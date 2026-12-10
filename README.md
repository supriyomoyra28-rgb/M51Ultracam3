# M51 UltraCam v8.5 Zoom SR-2

An Android camera app tuned for the **Samsung Galaxy M51** (Snapdragon 730G / Adreno 618 / Sony IMX682):
Jetpack Compose UI, CameraX + Camera2, an OpenGL ES 3.0 LUT viewfinder and a C++17 NDK ISP.

The buildable Android project lives in `M51UltraCam_v8.4_PortraitZoom_Project.zip`; GitHub Actions
unzips it and produces an installable debug APK.

## v8.5 — super-res done in the right order

A burst resampled straight onto a 1080 px output grid at 50x spreads a ~1 px sensor blur over ~13
output px, which no small deconvolution kernel can invert. `nativeMergeSuperResZoomV2` now fuses the
burst on a **2-3x ROI grid** (sensor scale), deconvolves there with a matched Gaussian PSF, and only
then upscales with Lanczos-3. Also fixes the macro pill: the 5 MP "aux" on this unit is a path of the
front camera, not a rear macro, and is now excluded.

## v8.4 — portrait & zoom, rebuilt

**Zoom.** The capture no longer goes through CameraX digital zoom: that made the HAL crop the sensor
and upscale the crop back to 4624 px, so a 50x frame held ~23 real pixels. The burst now reads the full
sensor and the ISP does the crop — 92 real pixels at 50x, four times the linear detail — followed by a
new magnification-matched clarity stage (radii from `outW / cropW`, bilateral pre-denoise, per-band
noise gating, overshoot clamp, reach-scaled chroma clean).

**Portrait.** 3-frame neutral-aligned fusion, then a dedicated studio stage: full-resolution matte
refinement (joint bilateral in the edge band), depth-ramped disc bokeh with highlight bloom,
frequency-separated skin, ML Kit face fill-light + eye snap, halo-clamped subject pop. New DEPTH /
SKIN / POP sliders in the portrait panel.

## v8.3 — install & workflow

* The CI APK now uses the same applicationId and signing key as a normal build, so it **upgrades the
  app in place** and keeps your settings (it no longer installs as `…camera.debug`).
* **MACRO 5MP** pill for the fixed-focus macro lens (identified by sensor size, because the HAL
  mislabels its facing); macro captures always use the JPEG single-frame path.
* **Tag-triggered releases**: `git tag v8.3.0 && git push origin v8.3.0` builds and publishes
  `M51UltraCam-v8.3.0.apk` on the Releases page — which is what the in-app updater reads.

## v8.2 — tuned to the measured sensor

On-device telemetry from this M51: main lens max still **4624×3468 (16 MP)**, exposure up to **526 ms**,
ISO up to **2560**, no OIS, MANUAL_SENSOR yes. So astro now plans its stack from those numbers —
**12 × 526 ms ≈ 6.3 s integration** — instead of asking for an impossible 2 s frame.

## v8.1 hardening for real M51 hardware

| Fix | Why it matters on this phone |
|---|---|
| HAL-clamped astro exposure | IMX682 max exposure is far below the old fixed 2 s → no more black/rejected astro bursts; exposure × ISO held constant |
| Tripod detection → long-exposure Night RAW | No OIS on the M51, so on a tripod the 1/4 s ceiling is dropped (GCam-style); handheld keeps it |
| Thermal guard | 730G throttles; stacks shrink (night 8→4, burst −2) before the HAL starts dropping frames |
| 4K capped at 30 fps | The Samsung encoder rejects 4K60 outright — the UI now drops to 1080p instead of failing |
| Viewer downsamples | Full 64 MP decode was ~256 MB → guaranteed OOM |
| HAL inspector | Live exposure/ISO ranges, OIS, MANUAL_SENSOR, thermal + tripod state |

## v8.0 highlights

| Feature | What it does |
|---|---|
| Hybrid Zoom Engine 5x–50x | Profile-capped interpolation (NATURAL/BALANCED/DETAIL/MAX), 6–10 sub-pixel RAW samples, 1/200 s anti-blur floor |
| Native Hybrid Zoom Refiner | Halo-guarded multi-scale sharpening, noise-gated edges, zoom-scaled chroma denoise, highlight guards (C++17) |
| Camera Assistant | Speed-vs-quality priority, HAL distortion correction, NIGHT 5/8/12 + ASTRO 8/12 stack depths |
| Cinema 24 | Locks AE fps range to 24/25/30/60 so 24p stays 24p |
| Pro editor handoff | OPEN IN → Lightroom / Capture One / Snapseed / DxO / Imaging Edge, plus XMP sidecar export |
| New icon | Golden six-blade aperture + deep-field star, adaptive + monochrome layers |

## v7.0 (still in)

| Feature | What it does |
|---|---|
| Persistent pro settings | Mode, engine, tune, toggles, zoom, video config and capture options survive restart |
| Pro Capture Suite | Self-timer (2–10 s), burst (3–10), intervalometer (2–30 s × 3–10), 3/5-frame HDR brackets |
| AI Director | Tappable best-mode suggestion from live ML Kit scene/face/histogram telemetry |
| Astro mode | 8–12 × 2 s ISO 1600 Bayer RAW frames stacked in C++17, JPEG night-stack fallback |
| HEIF output | Real `.heic` via androidx.heifwriter, JPEG fallback when the encoder refuses |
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
