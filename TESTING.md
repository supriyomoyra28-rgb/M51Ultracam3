# M51 UltraCam — 10-minute device test plan (Galaxy M51)

Nothing below can be verified in CI: the build proves it compiles, only the phone proves it *looks* right.
Run this in order after installing the v8.1 APK.

## 1. Launch & icon
- [ ] Launcher shows the new golden-aperture / star icon (round + squircle masks, themed icon on One UI).
- [ ] First launch restores last settings; kill the app from recents, relaunch, settings still there.

## 2. Zoom quality (the headline)
- [ ] Daylight, tripod or braced. Shoot 1x / 5x / 10x / 30x / 50x in `ZOOM DET`.
- [ ] Repeat 30x and 50x in `ZOOM MAX` and `ZOOM NATURAL`.
- Expected: 10x should be clearly crisp; 30x-50x should look like a *smaller but cleaner* image than v7
  (1080-1280 px), not a soft 2400 px one. Edge halos must not appear on window frames or signs.
- [ ] Same shots at dusk: check colour blotches — chroma denoise should visibly reduce them.
- [ ] At 50x, confirm the badge reads `50.0x • HYBRID DET 50X`.

## 3. Night + tripod
- [ ] Handheld NIGHT: badge absent, stack 8, output sharp.
- [ ] Phone on a table/tripod, NIGHT: `TRIPOD LOCKED — long exposure enabled` badge appears; capture status
      shows a longer exposure; output brighter and cleaner than handheld.
- [ ] Put the phone down and shake it: badge must disappear within ~1 second.

## 4. Astro
- [ ] ASTRO on a tripod in a dark sky. Status line should read something like `Astro RAW x8 — 0.20s ISO 1600
      (no OIS — tripod)` — **the seconds value is whatever your IMX682 actually supports**; if it is much
      shorter than 2 s that confirms the v8.1 clamp was needed.
- [ ] Compare with v8.0: v8.0 would produce a black or failed frame in the same scenario.

## 5. Thermal guard
- [ ] Record 4K30 for 5 minutes in the sun, then shoot three NIGHT frames back to back.
- [ ] Within a few minutes the `THERMAL WARM — stacks trimmed` badge should appear and night stacks should
      drop to 4 frames instead of 8. No dropped-frame artifacts in the output.

## 6. Video
- [ ] Select 4K then tap 60 fps: the UI must switch to 1080p on its own. Record 10 s — no failure toast.
- [ ] `LOCK 24fps` on: recorded file metadata should be 24 fps (check in Google Photos / VLC).

## 7. Storage, memory, sharing
- [ ] Take a 64 MP photo, open it in the in-app viewer: no crash, no long freeze (downsampled decode).
- [ ] `OPEN IN` shows Lightroom / Snapseed / etc. if installed; the file opens.
- [ ] `XMP` writes a sidecar; verify in Files at `DCIM/M51UltraCam` (or `Download/M51UltraCam`).
- [ ] HEIF pill on, shoot: file is `.heic` and opens in Google Photos. If the encoder refuses, it should
      silently be a `.jpg` — never a lost shot.

## 8. Telemetry dialog
- [ ] `(i)` shows `ACTIVE LENS HAL` with exposure ms range, ISO range, OIS flag, MANUAL_SENSOR,
      thermal label and tripod state. Note the max exposure — it is the number astro is clamped to.

## What to report back
- Zoom: is 30x/50x better, and is `DET` the right default vs `MAX`?
- Astro: the printed seconds + ISO.
- Thermal: how quickly the badge appears during 4K recording.
- Anything that looks over-sharpened (halos) or over-denoised (waxy) — the profile gains are one-line tunables
  in `nativeZoomFinisher` (`fineGain`, `midGain`, `chromaBlend`).
