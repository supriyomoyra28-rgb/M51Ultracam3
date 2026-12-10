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

## Measured on your unit (from the v8.1 telemetry screenshot)

| Lens | HAL | Max still | Exposure | ISO | Manual | OIS |
|---|---|---|---|---|---|---|
| ID 0 main | LEVEL_3 | 4624×3468 (16 MP) | 0.07 ms … **526 ms** | 40…2560 | yes | no |
| ID 1 front | LIMITED | 3264×2448 (8 MP) | 0.10 … 279 ms | 37…74666 | no | no |
| ID 2 ultrawide | LIMITED | 4000×3000 (12 MP) | 0.02 … 668 ms | 55…1333 | no | no |
| ID 3 | LIMITED | 2640×1980 (5 MP) | 0.10 … 279 ms | 37…74666 | no | no |

Consequences the app now accounts for (v8.2):

* **526 ms is the longest frame this sensor can take** — the old hard-coded 2 s astro frame was
  impossible here. v8.2 clamps to 526 ms, pushes ISO to the 2560 ceiling, and makes up the missing
  light with **frames**: it targets ~6 s of total integration (12 × 526 ms ≈ 6.3 s).
* The HAL exposes only **16 MP** on the main lens, so "64 MP SR" is a 2× Lanczos output, not native
  detail — expect 4000-4600 px of real resolution and 9248 px after Super-Res.
* 50x is a 4624/50 ≈ **92 px** sensor crop → v8.0-8.2 output ~1080 px of resolved detail by design.

## 9. Macro (v8.3)
- [ ] Lens row shows **MACRO 5MP**. Tap → preview switches to the 5 MP sensor; tap again → back to 1x main.
- [ ] Shoot a coin/text at ~4 cm: focus is fixed, so fill the frame by moving the phone, and check the shot
      is sharp where you aimed.
- [ ] While on macro, shutter uses the JPEG path (status never says "Bayer-SR" / "RAW").

## 10. Install & update (v8.3)
- [ ] Installing the new APK over the previous build must NOT create a second icon, and saved settings
      must survive. (If you still have the old `M51 UltraCam` debug copy, uninstall it once.)
- [ ] To publish: `git tag v8.3.0 && git push origin v8.3.0` → Actions runs **Release M51 UltraCam APK** →
      Releases page gets `M51UltraCam-v8.3.0.apk` → in-app **Check Updates** offers it.

## 11. Portrait studio (v8.4)
- [ ] Portrait panel (tap the f-stop chip) shows **DEPTH / SKIN / POP** sliders.
- [ ] Shoot a person against a window or a street: hair edge must follow real hair, not a cutout line.
- [ ] Background must get progressively blurrier with distance; the floor a metre behind the subject
      should stay readable at DEPTH ≈ 0.3 and melt at DEPTH ≈ 0.9.
- [ ] SKIN at 0.6: skin smooth but pores/lips/lashes still visible. At 1.0: soft. At 0: untouched.
- [ ] Backlit face should be lifted, not crushed; eyes should look crisper than the cheeks.

## 12. Zoom clarity (v8.4)
- [ ] Telemetry should show `Super-Res … full-sensor readout` during a ≥2x shot (proves the HAL zoom
      is no longer cropping the capture).
- [ ] At 25x-50x, flat areas (sky, walls) must be free of colour speckle, and edges crisp without a
      white rim. Compare a 10x and a 50x shot of a sign: letters should stay legible at 10x.
- [ ] Report if 50x still looks mushy — that would mean the sensor readout is still being cropped
      somewhere upstream.

## 13. Zoom SR-2 (v8.5)
- [ ] A 25x-50x shot should show `C++17 SR-2: fuse @3x sensor grid` in the capture status.
- [ ] Compare a 10x sign/text shot with v8.4: edges should be cleaner, with fewer stair-steps and no
      white rim. Flat areas must stay grain-free.
- [ ] If a shot fails, the app must fall back to `Sub-Pixel Drizzle` automatically and still save.

## 14. Macro (v8.5)
- [ ] On this unit the lens row should NOT show a MACRO pill any more (the 5 MP aux is a front path).
      If a pill appears, report its camera id from the telemetry list.

## What to report back
- Zoom: is 30x/50x better, and is `DET` the right default vs `MAX`?
- Astro: the printed seconds + ISO.
- Thermal: how quickly the badge appears during 4K recording.
- Anything that looks over-sharpened (halos) or over-denoised (waxy) — the profile gains are one-line tunables
  in `nativeZoomFinisher` (`fineGain`, `midGain`, `chromaBlend`).
