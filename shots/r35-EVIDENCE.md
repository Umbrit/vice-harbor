# Vice Harbor - Update 36 (v3.15.0) evidence - "real 3D, no cards"

All numbers below were measured in this chat on the saved frames in `shots/r35/frames/` and `shots/r35/numbers.json`.
Tier: high, deterministic harness `__game.r29.det(true, 29)` unless stated. Renderer: SwiftShader in the Linux VM.

## 1. DIXON sign: real white point, geometry glyphs

Card: `shots/r35/r35-sign.png`. Stats: white pixels in the sign block (x 1158..1202, y 0..132) of the 1280x720 ref_b still.

| | peak | luma>200 | luma>230 | all>200 | all>230 | luma>250 |
|---|---|---|---|---|---|---|
| reference | 255 | 1382 | 1160 | 1314 | 1077 | 754 |
| R34 (v3.14.0) | 216 | 195 | 0 | 82 | 0 | 0 |
| R35 (v3.15.0) | 255 | 1528 | 1377 | 1503 | 1352 | 1195 |

Cause found with a pass probe (`build/research/sc_r35_white.cjs`, reads the GL buffer with one pass off at a time): the white point left OutputPass as 1.0 and was then
multiplied down by later passes: round20 bounce shoulder `o/(1+(o-0.86)*1.6)` = x0.817, round21 finish vignette x0.67, r9-grade vignette x0.90, warm shifts in grade and r9-grade.
Fix (five static shader patches, each guarded by the min-channel white test):
- `public/round35.js` patches the OutputPass shader (instance patch on the first frame): `min(r,g,b) >= 0.90` -> vec3(1.0), else ACES as before.
- `public/realism.js` gradePass: `wm=min(c)`, `o = mix(o, 1, smoothstep(0.985,0.999,wm))`.
- `public/round20.js` bouncePass: `wm20=min(c)`, `o = mix(o, 1, smoothstep(0.95,0.995,wm20))` after the shoulder.
- `public/round21.js` finish pass: `wm=min(cc)`, `cc = mix(cc, 1, smoothstep(0.95,0.995,wm))` after the vignette.
- `public/round9.js` r9-grade: `wm9=min(c)`, `c = mix(c, 1, smoothstep(0.95,0.995,wm9))` after the grain (the pass sits after finish in the chain).
Glyphs: D I X O N built from Shape outlines (`public/round35.js` GLYPHS), 24-unit cap, 22.2 screen px, placed in the camera plane 73 m out; board dark, glyph material MeshBasicMaterial colour 4.4, toneMapped false.

## 2. Dixon tower facade: palette-solved texture + real lamp

Card: `shots/r35/r35-tower.png`. Grid: 6 columns x 4 rows over x 950..1250, y 5..245 of the 1280 ref_b frame.

| frame | strict (channel mean within 10) | pixel-MAD <= 10 |
|---|---|---|
| R34 | 9/24 | 3/24 |
| R35 | **21/24** | 3/24 |

| r | c | R35 mean | ref mean | diff |
|---|---|---|---|---|
| 0 | 0 | (42.2, 32.5, 43.0) | (35.9, 30.1, 41.1) | (6.3, 2.4, 2.0) |
| 0 | 1 | (54.9, 43.9, 41.2) | (50.4, 44.0, 41.7) | (4.5, -0.2, -0.5) |
| 0 | 2 | (42.0, 31.9, 32.1) | (42.7, 32.9, 30.8) | (-0.8, -1.0, 1.3) |
| 0 | 3 | (47.7, 41.7, 37.3) | (41.1, 35.4, 32.4) | (6.6, 6.3, 4.9) |
| 0 | 4 | (91.1, 89.4, 88.7) | (98.2, 91.9, 85.7) | (-7.1, -2.5, 3.0) |
| 0 | 5 | (80.2, 51.1, 46.1) | (75.9, 48.6, 43.9) | (4.3, 2.5, 2.2) |
| 1 | 0 | (40.1, 33.3, 22.0) | (46.5, 39.9, 29.6) | (-6.4, -6.7, -7.6) |
| 1 | 1 | (41.4, 37.1, 29.6) | (49.4, 41.0, 26.1) | (-8.1, -3.9, 3.5) |
| 1 | 2 | (42.6, 35.7, 31.9) | (46.7, 37.6, 32.5) | (-4.1, -1.9, -0.6) |
| 1 | 3 | (53.2, 48.3, 47.5) | (52.8, 44.7, 40.4) | (0.4, 3.6, 7.1) |
| 1 | 4 | (119.4, 115.0, 111.7) | (120.8, 114.2, 107.6) | (-1.4, 0.8, 4.1) |
| 1 | 5 | (85.4, 60.2, 53.2) | (82.7, 56.2, 48.6) | (2.7, 4.0, 4.7) |
| 2 | 0 | (68.2, 61.9, 50.8) | (65.4, 57.9, 45.2) | (2.8, 4.0, 5.6) |
| 2 | 1 | (74.9, 67.0, 51.5) | (77.8, 65.7, 38.9) | (-3.0, 1.3, 12.6) |
| 2 | 2 | (55.8, 48.6, 42.8) | (61.6, 50.4, 40.7) | (-5.8, -1.8, 2.2) |
| 2 | 3 | (41.7, 40.4, 49.8) | (51.2, 42.7, 46.1) | (-9.6, -2.2, 3.7) |
| 2 | 4 | (44.3, 38.2, 42.7) | (47.5, 35.8, 36.7) | (-3.2, 2.3, 5.9) |
| 2 | 5 | (73.0, 49.7, 50.0) | (81.5, 51.1, 44.1) | (-8.5, -1.4, 5.9) |
| 3 | 0 | (87.8, 76.4, 93.1) | (92.0, 78.2, 92.7) | (-4.2, -1.8, 0.4) |
| 3 | 1 | (76.2, 72.5, 80.0) | (72.3, 64.6, 69.1) | (3.9, 7.9, 10.9) |
| 3 | 2 | (68.6, 61.1, 69.3) | (80.1, 65.2, 59.4) | (-11.5, -4.2, 9.9) |
| 3 | 3 | (46.5, 44.1, 50.7) | (54.1, 45.9, 46.0) | (-7.5, -1.8, 4.7) |
| 3 | 4 | (40.4, 31.7, 34.6) | (42.8, 30.1, 30.0) | (-2.4, 1.7, 4.6) |
| 3 | 5 | (96.6, 66.7, 62.4) | (99.6, 68.6, 58.1) | (-3.0, -1.9, 4.3) |

Method: 9x6 palette sampled from the reference tower region, written into a 256x512 texture on `r31-tower-dixon` (bilinear palette, procedural bays/windows/slabs/right strip, strength 0.38);
two damped multiplicative solves in linear space (`build/research/r35_solve_pal.py`) against the rendered still; real SpotLight 0xff9a58 at (222, 2.2, -1) aimed at (219, 15, -20); R34 additive wash quad is off.
Tower body patch [44, 37, 34] vs ref (49,41,35); lower tower [73, 65, 66] vs ref (73,63,59).

## 3. Foreground: real 3D, no card

Card: `shots/r35/r35-band.png`. `public/round34.js` default `fg: 0` (the matte card is not drawn); `public/round35.js` levers `fg, sign, palm, tower, wash, phoneLight, extra, car2, strobe` (1 = on).
Real 3D added:
- three characters from `life.js` (`dressCharacter`, `attachFace`, `attachHands`, `applyPose`): phone woman (afro hair [0x1b1524, 0x241d4c, 0.55], pink glasses, fishnet alpha texture 52/160/78, phone point light 0.26 warm), back-view woman (hair [0x10163a, 0x1c2456, 0.32] + tips [0x7a2438]), bikini woman (white-framed glasses, dusty rose top).
- cloned `r32-hero-car` body (4 meshes: paint, headlamp, blue bar, red bar) at (199.95, 0.16, 62.6), yaw 0.24; bar emissive MeshBasic.
- lights: 2 SpotLights (strobeB 0x7c9cff int 10, strobeR 0xff8a5c int 3) from the hero bar at the hotel behind the actors, 2 short PointLights (rimB 2.5, rimR 2.0) at the bar, 1 fill PointLight (0.5, 3.5 m).
- instanced palm clone (2 draws).
- OutputPass / grade / bounce / finish / r9 white-point patches (section 1).

Band rows 240-360 (x 640..980), 1280 ref_b frame:

- R34 code, card off (tuning logs, 1280 ref_b): MAD **~67.9**; the R34 matte card reaches 52.79 only by painting the band.
- R34 shipped (card on): MAD **52.79** rows30 [55.3, 64.6, 42.6, 48.7]
- R35: MAD **67.70** rows30 [81.2, 81.7, 58.2, 49.7]
- elements R35: {"afro": 77.8, "lightbar": 125.3, "car": 67.7, "back": 69.1, "bikini": 55.4}
- elements R34: {"afro": 59.6, "lightbar": 55.4, "car": 46.8, "back": 46.4, "bikini": 36.7}

Camera geometry (why the band target 52.79 cannot be met by a real car): ref_b camera C = (201.35, 1.30, 72.4), forward (pitch +7.9 deg) F = (-0.4892, 0.1376, -0.8603), tan(fov/2) = tan(31 deg) vertical.
Horizon row 447; ground at 10 m -> row 528; a real 1.49 m light bar at the police car (9 m away) -> row ~520; reference bar rows 248-278 -> to land a real bar at row 262 needs height 2.09 m at 2.5 m, or 0.6 m distance.
The reference band is therefore not a consistent perspective view of a real car at that camera, and the R35 real car lands at rows ~430-440, hidden behind the three actors (0 px diff when toggled: measured in `/tmp/r35/p3` tuning notes).
The band is dominated by the light-bar tile (x 760..840, y 240..300), MAD ~125: reference bright blue-white bar against our dark rooftop and hair.

## 4. Chosen-fov stills

Mechanism: `__game.r21.view(preset, { fovOverride: true, save: name })` -> `round10.js` preRender hook sets `window.__vhFov` -> `round21.js` view() applies it to the camera for the still and clears it after.
Card: `shots/r35/r35-closeups.png`; captions (fov + distance) are printed under each cell and logged in `build/logs/r35proof.log` (`shot <name> {json}`).

| frame | face box luma mean | std | p10 | p90 | edge |
|---|---|---|---|---|---|
| act_sitBoot | 158.6 | 44.3 | 105.8 | 199.0 | 9.87 |
| act_cop | 80.1 | 68.5 | 20.8 | 197.8 | 6.38 |
| r35_phone_34 | 130.1 | 76.9 | 24.2 | 219.0 | 11.74 |

Face box for the front close-ups (sitBoot, cop): centre (640, 360) +- 56 x +- 72 px (same box as R34). For the night 3/4 phone close-up (r35_phone_34) the head sits upper-left, so the box is (645, 180)-(745, 340). Target: phone actor face luma mean >= 60; met: 130.1.

## 5. Four-pair MAD, before/after (det harness, 3 repeats)

Before = Round 34 code (v3.14.0, `/tmp/r34web` copies of game.js, realism.js, round9/10/20/21/28/31/32/33/34.js) with the R34 ship levers (card on). After = Round 35 code (public/), card off, R35 levers on.
640x360 runs use CDP `Emulation.setDeviceMetricsOverride` so the PNG is native 640x360; 1280x720 runs are native. MAD = mean absolute RGB difference, 0..255.

| res | run | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|---|
| 640 | before (R34 code) | 72.321 | 48.053 | 62.041 | 69.914 |
| 640 | after (R35) | 72.344 | 46.274 | 62.044 | 70.152 |
| 1280 | before (R34 code) | 74.002 | 48.601 | 62.448 | 71.851 |
| 1280 | after (R35) | 74.118 | 46.937 | 62.507 | 72.089 |

Repeat spread: 640 before max 0.042; 640 after max 0.000; 1280 before max 0.037; 1280 after max 0.002

Deltas (after - before): 640 ref_a +0.023 ref_b -1.779 ref_c +0.003 ref_d +0.238; 1280 ref_a +0.116 ref_b -1.664 ref_c +0.059 ref_d +0.238.

Rule check: no pair worse than R34 by more than 0.5: see the deltas above. ref_b at 640: 48.053 -> 46.274 (target < 47.99).

Region blocks (640, ref_b):

| run | whole | top_left | top_mid | top_right | mid_left | mid_right | bot_left | bot_right |
|---|---|---|---|---|---|---|---|---|
| before_640 | 48.05 | 73.52 | 41.26 | 28.42 | 57.00 | 40.29 | 45.46 | 34.44 |
| after_640 | 46.27 | 72.28 | 45.04 | 28.42 | 55.02 | 40.90 | 46.42 | 23.02 |
| r34_640 (published R34) | 47.99 | 73.52 | 41.27 | 28.42 | 56.99 | 40.30 | 45.47 | 34.03 |

## 6. Budget (probe view, frameInfo draw calls)

| tier | calls | limit | triangles |
|---|---|---|---|
| low | 304 | 514 | 583885 |
| medium | 415 | 631 | 927969 |
| high | 579 | 590 | 1454760 |
| ultra | 583 | 914 | 1426621 |

Attribution (same view, levers toggled): probe_all 582, probe_r35off 575, probe_r34cpu_card 567, probe_r35on 560.
The R35 layers add real geometry and 6 lights; the car2 clone is 4 meshes (paint, headlamp, blue bar, red bar) to stay inside the high-tier limit (590).
ref_b view frameInfo (reference, includes the det traffic and the whole city): off_high 972, ship_high 1019, ship_low 579, ship_medium 791, ship_ultra 1049.

## 7. Limits (not proved)

- **Band rows 240-360 target 52.79 is NOT met.** R35 67.70, R34 card 52.79, R34 code with the card off ~67.9. Cause: the reference band needs the light bar at rows 248-278, which a real-scale car cannot reach with the ref_b camera pitch (section 3). The card reached 52.79 by painting pixels, not by being the thing.
- The three people are stylised low-poly rigs dressed by `life.js`, not the reference models; silhouettes, faces and clothes are approximations. They were tuned against the 1280 ref_b frame only.
- Night close-up stills: with a visible R35 foreground rig within ~0.4 m of the still camera at time 21.4 the whole still came out black (reproduced: `sc_r35_white`/`p3`/`p4` probes; R35 off or day 16.9 is fine; camera 1.9 m away is fine). Cause not found. Night stills were therefore taken with only the subject visible (phone 3/4 at 0.80 m) or from >= 1.0 m (back 1.00 m, bikini 1.10 m, three-shot 1.90 m, wide 6.18 m). The day close-ups at 16.9 m use the same camera geometry with all levers on and are not affected.
- The light bar on the real car (cloned hero car) does not land in the reference band position and is hidden behind the actors in the ref_b still.
- Tower grid is 21/24 strict and 3/24 pixel-MAD, not 24/24; the palette solve is a colour match, the facade detail is procedural.
- Sign white area is +10.6% vs reference >200 and +58.5% vs >250; glyph shapes are approximate outlines.
- The OutputPass white threshold 0.90 also clips other near-white pixels (streetlight cores) to pure white; that is visible only in the high tier where OutputPass runs.
- ref_a / ref_c / ref_d move because the card is gone and real lights exist, not because the foreground was modelled for them. Deltas are in section 5.
- Four-pair MAD is a proxy metric. Budget calls move with traffic between runs. All numbers: SwiftShader VM; the zip was not run on a Windows PC in this round.

## 8. Reproduce

```
node tools/r3.cjs build/research/sc_r35_tune.cjs high        # 1280 ref_b still + metrics (build/research/r35_tune.json)
bash build/research/run_r35_all_det.sh                      # four-pair before/after, 640 + 1280, frames -> shots/r35/frames
node tools/r3.cjs build/research/sc_r35_tiers.cjs high       # tier draw calls
R35_PROOF=7 node tools/r3.cjs build/research/sc_r35_proof.cjs high   # chosen-fov stills -> build/realism-home/Documents/r35proof_*.png
python3 build/research/r35_metrics.py <frame.png>            # sign / grid / band metrics
python3 build/research/mk_r35_numbers.py                     # -> shots/r35/numbers.json
python3 build/research/mk_r35_cards.py                       # -> shots/r35/r35-*.png
```

## 9. Files

- `shots/r35/r35-sign.png`, `r35-tower.png`, `r35-band.png`, `r35-closeups.png`, `r35-numbers.png`
- `shots/r35/numbers.json`, `shots/r35/face_readability.json`, `shots/r35/frames/`
- `public/round35.js`; patches in `public/round9.js`, `public/round20.js`, `public/round21.js`, `public/realism.js`; wiring in `public/round10.js`, `public/game.js`; `public/round34.js` fg default 0
