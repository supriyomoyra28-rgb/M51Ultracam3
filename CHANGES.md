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

- **Not compiled.** The sandbox has no Android SDK, so the APK wasn't built. The edited Kotlin files
  were checked for syntax with a tree-sitter Kotlin parser, which passes. Type checking happens when
  the GitHub Actions build runs.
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
