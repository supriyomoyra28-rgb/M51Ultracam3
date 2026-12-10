# M51 UltraCam — Changes (Galaxy M51 camera fixes)

Source changes are applied inside `M51UltraCam_v6.0_Levoy_BayerSR_Project (1).zip`, which is what
`.github/workflows/build-apk.yml` builds from. `patches/m51-camera-fixes.patch` is the same change as
a readable diff for review.

## Fixes

1. **RAW .DNG toggle no longer swallows other modes** (`ui/CameraScreen.kt`)
   - Before: with "RAW .DNG" on, the standalone DNG branch ran first for every non-OCR mode.
     HDR+, Night, and Portrait shots became one unprocessed frame, and a 5x zoom shot saved a
     full-frame, unzoomed DNG.
   - Now: standalone DNG is used only for AI AUTO and PRO shots at zoom below 1.8x. Zoom shots
     on AI AUTO, HDR+, and PRO still get a DNG sidecar through the Bayer Super-Res path.

2. **Correct EXIF metadata** (`storage/MediaSaver.kt`)
   - Software tag said "M51 UltraCam v4.3 Xperia 64MP", a leftover from another build. It now reads
     "M51 UltraCam v6.0 Levoy BayerSR".
   - Added `DateTime` and `DateTimeOriginal`, which were missing.
   - Orientation is set to normal, because pixels are already rotated upright before saving.

3. **HDR+ exposure brackets are now reliable** (`engine/M51CameraController.kt`)
   - Before: exposure compensation was changed without waiting for CameraX to apply it, then the
     code slept a fixed 220 ms. A zero-shutter-lag frame from the previous EV could be reused,
     which would make the three brackets nearly identical.
   - Now: waits for the CameraX future to complete, then keeps the 220 ms settle time.

4. **Max JPEG quality for multi-frame inputs** (`engine/M51CameraController.kt`)
   - `ImageCapture` now uses `setJpegQuality(100)`. HDR+, Night, and Super-Res decode these JPEGs,
     so compression noise hurts alignment and merging.

## Not verified

- **v6.0 round not compiled at the time.** The v7.0 project now builds green in GitHub Actions.
- **Not tested on a Galaxy M51.** The changes are logic fixes. Image quality still needs device
  testing before anyone calls it "flagship".

## Not changed (decisions for you)

- `versionName` / `versionCode` are unchanged. Bumping them affects `UpdateChecker`, which compares
  `BuildConfig.VERSION_NAME` against the latest release tag.
- The signing keystore and its passwords are still committed in `app/`.
- Night and HDR+ still stack JPEG frames. Moving them to the RAW burst path would be the next
  biggest quality gain on the M51, but it needs device testing for exposure and timing.

## Round 2 — RAW Night Sight and fallbacks

5. **Night Sight on the 10-bit Bayer RAW path** (`engine/M51CameraController.kt`, `engine/BayerRawBurstCapturer.kt`)
   - NIGHT now captures 6 RAW frames when the camera supports RAW and zoom is below 1.8x.
   - A new `maxShutterCapNs` ceiling (1/4 s) shortens long AE exposures and raises ISO to match.
     All frames then share one fixed exposure, so the Bayer-domain stack stays consistent.
   - Alignment, merge, and tone mapping reuse the existing C++17 RAW HDR+ pipeline.

6. **Fallbacks instead of dead ends** (`ui/CameraScreen.kt`)
   - RAW+ falls back to the HDR+ JPEG pipeline if the RAW burst fails.
   - Bayer Super-Res zoom falls back to the JPEG Super-Res pipeline at the same zoom.
   - Night RAW falls back to the JPEG night stack.
   - Each fallback rebinds the preview first, because a RAW burst releases the camera.
   - The capture logic is now one `triggerCapture()` with a shared `runJpegCapture()`.

Still not verified on a device. The changes compile in GitHub Actions, but image quality and timing need testing on a Galaxy M51.

## Round 3 — v7.0 Pro Capture Suite

The project zip is now `M51UltraCam_v7.0_ProCaptureSuite_Project.zip` (the v6.0 zip was replaced).
`patches/m51-v7-pro-capture-suite.patch` is the full diff against the v6.0 source.

New files:

- `settings/CameraSettingsStore.kt` — 33-key `SharedPreferences` store + `CameraSettings` data class.
- `ai/SmartSceneAdvisor.kt` — pure, testable AI Director logic (no Android/ML Kit dependency).
- `model/CaptureStats.kt` — per-shot pipeline/timing/size telemetry.

7. **Persistent pro settings** (`ui/CameraScreen.kt`, `settings/CameraSettingsStore.kt`)
   - Settings are restored before `initialize()` and saved (debounced 500 ms) on every change.
   - Zoom, tune sliders, LUT strength, video config, flash, grid, WB, RAW/AI toggles and the new
     capture-suite options all survive restart and process death.

8. **Pro Capture Suite** (`ui/CameraScreen.kt`, `engine/M51CameraController.kt`)
   - Self-timer 2/3/5/10 s with a full-screen countdown that can be cancelled by tapping.
   - Burst 3/5/7/10 frames via `captureBurstPhotos()` (AI AUTO / PRO at zoom < 1.8x).
   - Intervalometer every 2/5/10/30 s × 3/5/10 shots, with a tappable stop badge.
   - HDR bracket count is configurable (3 frames at −1.5/0/+1.5 EV, or 5 at −2…+2 EV).

9. **AI Director** (`ai/SmartSceneAdvisor.kt`, `ui/CameraScreen.kt`)
   - Suggests SCAN for text, PORTRAIT when faces are present, NIGHT in low light, HDR+ when both
     histogram ends carry mass, and AI AUTO when the scene becomes balanced.
   - Presented as one tappable chip; it never changes the mode on its own.

10. **Astro mode** (`model/CameraModels.kt`, `engine/M51CameraController.kt`, `ui/CameraScreen.kt`)
    - New `CaptureMode.ASTRO`; 8 fixed 2 s / ISO 1600 RAW frames go through `captureRawBurst()`
      and the C++17 RAW stack, with a JPEG night-stack fallback.

11. **HEIF output** (`model/CameraModels.kt`, `storage/HeifEncoder.kt`, `storage/MediaSaver.kt`)
    - `ImageFormatChoice.HEIF` writes `.heic` through `androidx.heifwriter` — one HEVC intra frame in a
      real HEIF container, bitmap converted to planar I420 in 64-row bands.
    - The encode runs before the MediaStore insert, so the filename/MIME always match the bytes;
      if the device's HEVC encoder refuses, the shot is saved as JPEG (never lost).
    - EXIF is written for JPEG only.

12. **Gallery strip, viewer and telemetry** (`ui/CameraScreen.kt`, `storage/MediaSaver.kt`)
    - Last 8 shots shown above the mode selector; viewer supports share and delete.
    - `CaptureStats` records backend, engine, processing time and file size for every shot.

13. **Video: 60 fps and EIS toggle** (`model/CameraModels.kt`, `engine/M51CameraController.kt`, `ui/CameraScreen.kt`)
    - `ProVideoConfig.stabilizationEnabled` drives `CONTROL_VIDEO_STABILIZATION_MODE`
      (default true, i.e. unchanged behaviour) and the config is re-bound when it changes.

14. **Version bump** — `versionCode 16`, `versionName "7.0.0-ProCaptureSuite"`. `UpdateChecker`
    still compares the version string, so publish the release tag as `v7.0.0-ProCaptureSuite`.

Verified: the project compiles end-to-end in GitHub Actions (`assembleDebug`, Kotlin + C++17 NDK)
on this branch. Still not tested on a physical Galaxy M51.

15. **Update checker: numeric version comparison** (`update/UpdateChecker.kt`)
    - Before: any tag != installed version counted as an update, so an older release offered a
      "downgrade update", and the debug `-debug` suffix needed string surgery.
    - Now: `isNewerVersion()` compares dotted components; non-numeric tags still fall back to
      inequality so odd releases are never hidden.

## Round 4 — v8.0 Hybrid Zoom

The project zip is now `M51UltraCam_v8.0_HybridZoom_Project.zip`.
`patches/m51-v8-hybrid-zoom.patch` is the full diff against the v7.0 source.

### Fix: 50x zoom was interpolation, not detail

The old Bayer-SR merge produced a fixed 2400 px long edge for anything above 15x. A 50x crop of a
4000 px RAW is ~80 px wide, so that was a **30x interpolation** — the reason 30x-50x shots looked
smeared no matter how many frames were stacked. v8.0 changes the math:

16. **Profile-capped output resolution** (`model/CameraModels.kt`, `processing/ComputationalPipeline.kt`)
    - `ZoomQualityProfile` = NATURAL (5 px per sensor px), BALANCED (8), DETAIL (10, default), MAX (16).
    - Output long edge = `clamp(roiLong * profile.maxUpscale, 1080, legacyTarget)`.
    - 50x now lands at 1080–1280 px of genuinely resolved detail instead of 2400 px of guesswork.

17. **Adaptive sub-pixel sampling** (`engine/M51CameraController.kt`)
    - 6 RAW frames below 8x, 8 up to 20x, 10 above — Levoy-style drizzle only gains resolution from
      more shifted samples.
    - Anti-blur floor tightens with reach: 1/160 s from 5x, 1/200 s from 10x.

18. **Native Hybrid Zoom Refiner** (`cpp/m51_native_isp.cpp`, `nativeisp/NativeIspBridge.kt`,
    `processing/ComputationalPipeline.kt`)
    - `nativeZoomFinisher`: 6-core, luminance-only multi-scale unsharp (radius 1–3 and 4–12).
    - **Halo guard**: the fine correction is clamped to the local contrast envelope, so hard edges
      never gain white rims (the classic failure of aggressive sharpening).
    - Noise-gated edges from a measured MAD noise floor; zoom-scaled chroma denoise (radius 1–4);
      highlight roll-off and shadow guard.
    - Applied to both the Bayer-SR path and the JPEG Super-Res path, ramped in from 1.8x to 4x.

19. **Camera Assistant (One UI / Expert RAW parity)** (`model/CameraModels.kt`,
    `engine/M51CameraController.kt`, `ui/CameraScreen.kt`)
    - `CaptureAssistantConfig`: speed-vs-quality capture priority, HAL `DISTORTION_CORRECTION_MODE`,
      NIGHT 5/8/12 and ASTRO 8/12 stack depths.

20. **Cinema 24** (`model/CameraModels.kt`, `engine/M51CameraController.kt`)
    - `ProVideoConfig.lockCinemaFps` sets `CONTROL_AE_TARGET_FPS_RANGE` to the selected cadence so the
      HAL cannot drift 24p footage to 30 fps.

21. **Pro editor handoff** (`storage/ProEditorBridge.kt`, `ui/CameraScreen.kt`)
    - OPEN IN chooser targets Lightroom, Capture One, Snapseed, DxO PhotoLab and Imaging Edge with the
      right MIME per format (DNG / HEIC / JPEG).
    - XMP sidecar export (mode, engine, zoom, profile, ISO, shutter as keywords) written next to the
      photo, falling back to Download/M51UltraCam.

22. **New launcher icon** (`res/drawable/ic_launcher_*.xml`) — golden six-blade aperture around a
    deep-field star on a night-sky gradient, plus a monochrome themed layer.

Version: `versionCode 17`, `versionName "8.0.0-HybridZoom"`.

## Round 5 — v8.1 "M51-Hardened"

Everything here is a device-reality fix: the parts of a camera app that only break on real
Galaxy M51 hardware (Snapdragon 730G, IMX682 without OIS, 6 GB RAM, Samsung HAL).

23. **Astro exposure is clamped to the sensor's real limit** (`hardware/Camera2Caps.kt`,
    `engine/M51CameraController.kt`, `engine/BayerRawBurstCapturer.kt`)
    - Astro asked for a fixed 2 s / ISO 1600. The IMX682 reports a max exposure well below 2 s, so
      the HAL either ignored the request (black frame) or rejected the burst.
    - `Camera2Caps` now reads `SENSOR_INFO_EXPOSURE_TIME_RANGE`, `SENSOR_INFO_SENSITIVITY_RANGE`,
      `REQUEST_AVAILABLE_CAPABILITIES` and `LENS_INFO_AVAILABLE_OPTICAL_STABILIZATION` once per lens.
    - Astro computes `shutter = clamp(2 s, sensor range)` and keeps exposure × ISO constant, so a
      shorter ceiling is compensated with (clamped) ISO instead of producing a black frame.
    - The burst capturer additionally refuses manual ISO/exposure entirely when the lens has no
      `MANUAL_SENSOR` capability, and clamps otherwise.

24. **Tripod mode for Night RAW** (`hardware/StabilityMonitor.kt`, `engine/M51CameraController.kt`,
    `ui/CameraScreen.kt`)
    - A new accelerometer monitor classifies handheld vs still (deviation of the gravity vector).
    - On a tripod the 1/4 s anti-blur ceiling is dropped so AE can use the sensor's long end — the
      GCam "astrophotography on tripod" behaviour the M51 never had (it has no OIS).
    - Handheld keeps the ceiling. A `TRIPOD LOCKED` badge appears in NIGHT / ASTRO.

25. **Thermal guard** (`hardware/ThermalGuard.kt`, `engine/M51CameraController.kt`, `ui/CameraScreen.kt`)
    - Reads `PowerManager.getCurrentThermalStatus()` every 4 s.
    - MODERATE+: night stack 8 → 4 frames, HDR/NIGHT JPEG frames halved, Bayer-SR burst −2 frames.
    - SEVERE+: astro and night RAW return null so the JPEG path runs instead of a throttled burst.
    - A `THERMAL WARM/SEVERE` badge explains why the phone is shooting shallower stacks.

26. **4K60 is impossible on the 730G** (`model/CameraModels.kt`, `engine/M51CameraController.kt`,
    `ui/CameraScreen.kt`)
    - `ProVideoConfig.sanitized()` clamps 4K to 30 fps; the UI switches to 1080p when 60 fps is
      picked, and the GPU-LUT recorder only ever receives a sanitized config. No more "recording
      failed" after the encoder rejects the profile.

27. **Photo viewer no longer OOMs on 64 MP** (`ui/CameraScreen.kt`)
    - It used to `BitmapFactory.decodeFileDescriptor()` the full frame (~256 MB ARGB). It now probes
      bounds and samples down to ~2048 px on the long edge.

28. **HAL inspector in the telemetry dialog** (`ui/CameraScreen.kt`)
    - Shows the active lens's real exposure range, ISO range, OIS flag, MANUAL_SENSOR support,
      current thermal state and tripod state.

Version: `versionCode 18`, `versionName "8.1.0-M51Hardened"`.

## Round 6 — v8.2 "Astro-Tuned" (from on-device telemetry)

The v8.1 build was installed on the Galaxy M51 and its HAL inspector reported the real limits of this
unit: **main lens ID 0, LEVEL_3, max still 4624×3468 (16 MP), exposure 0.07 ms … 526 ms, ISO 40…2560,
no OIS, MANUAL_SENSOR yes.** That is ~1.2 stops less light per frame than the 2 s the astro mode was
designed around, so the mode needed retuning rather than clamping.

29. **Astro integration is now planned from the sensor, not from a constant**
    (`engine/M51CameraController.kt`)
    - Shutter stays clamped to the sensor max (526 ms here), ISO to the top of the range (2560).
    - Frame count is derived from a **6 s integration target**: `ceil(6 s / shutter)`, clamped 4…16 and
      never below the user's Camera Assistant setting → **12 frames × 526 ms ≈ 6.3 s** on this phone.
    - Progress line now prints exposure, ISO and total integration, e.g.
      `Astro RAW x12 — 526ms @ ISO 2560 = 6.3s integration (no OIS — tripod)`.
    - Thermal guard still halves the stack if the sensor is hot.

30. **HAL inspector readability** (`ui/CameraScreen.kt`)
    - Exposure values are formatted with real units (`0.07ms`, `526ms`, `1.6s`) instead of rounding
      0.07 ms to `0ms`.
    - New line shows the actual astro plan for the active lens:
      `Astro plan: 12 × 526ms ≈ 6.3s`.

31. **Device numbers recorded** (`TESTING.md`) — per-lens HAL table for this unit, plus what it means
    for the "64 MP" and 50x claims (16 MP native, 2× Lanczos SR, 92 px crop at 50x).

Version: `versionCode 19`, `versionName "8.2.0-AstroTuned"`.

## Round 7 — v8.3 "Pro-Workflow"

32. **The APK now upgrades in place** (`app/build.gradle.kts`)
    - The debug build type had `applicationIdSuffix = ".debug"` and `versionNameSuffix = "-debug"`,
      so every CI APK installed as a *second* app (`com.m51ultracam.camera.debug`) with its own
      settings store.
    - Both suffixes are gone: same `applicationId`, same committed signing key → the artifact installs
      straight over the existing M51 UltraCam and keeps saved settings. (Uninstall the old
      `...camera.debug` copy once.)

33. **MACRO mode for the 5 MP fixed-focus lens** (`ui/CameraScreen.kt`)
    - The M51 macro is reported by the Samsung HAL with a "FRONT" facing value, so it is identified by
      sensor size instead: any still sensor under 8 MP that is not the main (0) or selfie (1) lens.
    - New `MACRO 5MP` pill in the lens row switches to it, and switches back to the main lens on a
      second tap.
    - Captures on the macro lens are forced to the JPEG single-frame path — it has no manual sensor,
      no useful RAW stack, and multi-frame alignment only adds ghosting at macro distances.

34. **Tag-triggered releases** (`.github/workflows/release-apk.yml`)
    - Pushing a tag like `v8.3.0` builds the APK and publishes it as a GitHub Release with
      `M51UltraCam-<tag>.apk` attached, using `permissions: contents: write`.
    - That is exactly what the in-app `UpdateChecker` reads (`/releases/latest` → first `.apk` asset),
      so "Check Updates" finally has a permanent, installable download to offer.

Version: `versionCode 20`, `versionName "8.3.0-ProWorkflow"`.

## Round 8 — v8.4 "Portrait + Zoom" (the two complaints, at the root)

### Zoom: the resolution was being thrown away before our pipeline ever saw it

35. **CameraX zoom no longer crops the capture** (`engine/M51CameraController.kt`)
    - The app pushed CameraX digital zoom up to 4x. The HAL then crops the sensor and **upscales the
      crop back to 4624 px**, so at 50x the frame our ISP received contained only ≈23 px of real
      sensor data — the rest was Samsung interpolation — and our drizzle then magnified that.
    - The burst now drops the use-case zoom back to **1.0 for the capture** (preview keeps its zoom)
      and crops in our own ISP: 4624/50 = **92 real pixels** instead of 23. That is 4x more linear
      detail at maximum reach before any processing.
    - Burst depth also scales with reach: 6 frames ≤8x, 8 frames ≤20x, 10 frames beyond, minus 2 when
      thermally throttled.

36. **New stage: `nativeZoomClarityRestore` — magnification-matched band reconstruction**
    - The old finisher sharpened with 1-3 px and 4-12 px kernels. At 40x one sensor pixel covers ~10
      output pixels, so the blur being fought was ~10 px wide: fixed kernels only added crunch.
    - Radii are now derived from the measured `outW / cropW` (fine 0.25×, mid 0.60×, coarse 1.25×),
      with gains weighted to partially invert a Gaussian PSF, per-band noise gating, and an overshoot
      clamp so hard edges gain no rim.
    - New **edge-preserving pre-denoise before sharpening** (3x3 bilateral, range sigma from the
      measured noise floor) — deconvolution-like gain on noisy data is exactly what made 50x crunchy.
    - Chroma is cleaned with a reach-scaled blur that only replaces colour in low-gradient areas,
      which removes the colour speckle without washing out real colour edges.
    - The Hybrid Zoom Refiner now backs off with reach (×0.42 at 25x+) so the image is not
      double-crunched.

### Portrait: rebuilt as a real portrait engine, not a mask blur

37. **Three aligned frames instead of one** (`engine/M51CameraController.kt`)
    - Portrait now fuses 3 frames (2 when throttled) through the tile-aligned stack in **neutral
      mode** — no night tone curve, no look — so the portrait stage is the only stage that grades.
      Result: skin and shadow noise drop roughly by √3 without a denoiser smearing pores.

38. **New stage: `nativeApplyPortraitStudio`** (`cpp/m51_native_isp.cpp`)
    - **Matte refinement:** the 512 px neural mask is guided-filtered at half resolution and then
      refined *at full resolution* with a joint bilateral pass in the edge band — hair and shoulder
      boundaries follow the real edge instead of a 2 px staircase.
    - **Depth ramp:** blur radius is modulated per pixel by a distance proxy (background confidence +
      ground-plane prior), so the floor behind the subject stays readable and the far background
      melts — the difference between "portrait lens" and "pasted cutout". Slider: DEPTH.
    - **Disc bokeh + highlight bloom:** three cascaded boxes give a near-disc PSF, and background
      speculars are re-blurred wider and added back, producing round bokeh balls.
    - **Skin pipeline:** YCbCr skin detection + frequency separation (base smoothed, pore-level detail
      retained), never bleeding into hair, eyes or lips. Slider: SKIN.
    - **Face light + eye snap:** ML Kit accurate face boxes drive a radial fill light on under-exposed
      faces and a stronger micro-contrast pass over the eye band.
    - **Subject pop:** halo-clamped micro-contrast on the foreground only, plus mild background
      desaturation, cool shift and vignette. Slider: POP.

39. **UI** (`ui/CameraScreen.kt`): portrait panel gains DEPTH / SKIN / POP sliders next to the f-stop
    and bokeh-shape chips; all three persist in `CameraSettingsStore`.

40. **Native signature change:** `nativeAlignAndStackNight(..., nightTone, gradeOutput)` — night and
    astro pass `true, true`, portrait passes `false, false`.

Version: `versionCode 21`, `versionName "8.4.0-PortraitZoom"`.

## v8.4.1 — safety patch on the optical-readout fix

41. **Verify the zoom reset before trusting it** (`engine/M51CameraController.kt`)
    - The v8.4 capture drops the use-case zoom to 1.0 for the burst. If that request were ever
      ignored, cropping as if it had succeeded would magnify an already-upscaled frame — worse than
      the original bug. The burst now reads back `cameraInfo.zoomState.zoomRatio` and computes the crop
      factor from the value the camera actually reports.

Version: `versionCode 22`, `versionName "8.4.1-PortraitZoom"`.

## Round 9 — v8.5 "Zoom SR-2" (+ the macro path your telemetry exposed)

42. **Macro pill was pointing at the selfie aux, not a rear macro** (`ui/CameraScreen.kt`)
    - On-device telemetry from the real unit: ID 3 reports **3.75 mm, ISO 37-74666, 0.10-279 ms** —
      exactly the 8 MP front camera's signature (ID 1), i.e. it is a depth/aux path of the selfie
      sensor reported with a "Front" facing value. v8.3's size-only heuristic ("under 8 MP, not 0/1")
      therefore switched the rear view to a front camera.
    - The macro path must now be **rear-facing** *and* must not clone the selfie camera's focal
      length / ISO range / exposure range. On this unit no such path is exposed, so the MACRO pill is
      correctly hidden instead of opening the wrong camera.

43. **New stage: `nativeMergeSuperResZoomV2` — fuse at sensor scale, deconvolve there, upscale last**
    - V1 resampled every burst frame straight onto the *output* grid, so at 50x the PSF it had to
      invert (~1.1 sensor px) was ~13 output px wide. A 3x3 R-L kernel cannot invert a 13 px blur; it
      only adds local contrast. That is the structural reason 50x read as "mushy detail with crunch".
    - V2 fuses the burst on a **fine grid of 2-3x the cropped ROI** (40-90 k px at 50x, so it is
      cheap), where the PSF is 2-4 px and genuinely invertible, runs 3-8 damped R-L iterations with a
      matched separable Gaussian PSF, a ratio clamp and a noise gate, and only then resamples to the
      delivery size with **Lanczos-3 + anti-ringing clamp**.
    - Colour is carried by the luminance ratio, so no fringes are introduced.
    - Selected automatically when the output-per-sensor-pixel factor is >= 3; V1 remains the fallback,
      and the delivery size policy is unchanged so the crop never moves between stages.

44. **Telemetry** now identifies the ISP as `SR-2 Zoom + Clarity Restore` and the build as v8.5.

Version: `versionCode 23`, `versionName "8.5.0-ZoomSR2"`.
