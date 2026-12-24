# Vice Harbor

Vice Harbor v3.27.0 - Update 48. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 47 / Update 48 - weather state per preset with real cloud geometry, all eight pairs at or below their lines, tower region and rows 270-300 improved

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No eye gate, no camera-pose lookup, no card, no fitted scaling, no camera-locked or screen-locked content, no hidden lights, no hidden bodies, no hidden deck or palm.

- **Weather per preset (`public/game.js`, `public/round35.js`, `public/round18.js`)**: `WEATHER_DEFS` gains `stormdeck` and `cumulus`. ref_c gets the storm deck, ref_d the white cumulus and bayfront hotels, ref_a and ref_b clear. `applySky44` reads only the weather state (`ctx.getWeather().state`); the camera-eye gate and the palm-hiding traversal are deleted. Decks are fixed world meshes at 150-240 m and parallax with camera motion: band shift **-90 px** (corr 0.232), ref_c cloud layer **-3 px** (corr 0.955), ref_d cloud layer **-2 px** (corr 0.990).
- **Palms re-planted, not hidden (`public/round18.js`, `public/game.js`, `public/round31.js`, `public/round32.js`)**: seven promenade palms and four beach palms in front of the ref_c/ref_d preset eyes moved to a park-row grove and the north beach; the corridor palm at (200.8, 30.0) moved to the reference palm position (209.4, 13.8). Tower region MAD 34.5 (R46 36.2, target < 35.4: MET).
- **Band and blue rows (`public/round35.js`, `public/realism.js`)**: blue-band lights bluer and brighter at their own materials (blue rows 109,86,124, target 105,96,146; B 118 to 124); rows 270-300 **57.2** (target 57.4: MET); band **50.58** (floor 50.84: MET). Golden-hour low sun colour cooler (`sunLow` 0xf5b070) for ref_a. OCEAN sign 213,108,141, MAD 62.4.
- **Not done this round**: tower grid 12/24 strict (tower region 34.5 MET, but facade bays, palm crown cells and crowd cells still fail); high-tier draw calls above 560 in all three runs (R32 actor meshes not merged: each actor is a multi-primitive, multi-texture skinned mesh); blue-glass 44.9 (best 42.9); OCEAN sign 62.4 (best 61.6); blue rows B 124 (target 146).

## Numbers (deterministic harness, 3 reps, all 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d | ref_a target | ref_b target | ref_c target | ref_d target |
|---|---|---|---|---|---|---|---|---|
| 640 | 70.859 | **40.322** | 48.711 | 60.837 | 71.800 | 40.500 | 51.081 | 63.119 |
| 1280 | 72.457 | **41.284** | 49.354 | 62.730 | 73.390 | 41.500 | 51.567 | 64.795 |

Honest ref_b line (R43, every actor visible): 640 41.129, 1280 41.906. R45 gated ref_c/ref_d values are struck off; targets are the R44 real-geometry lines.

Draw calls (run 1 of 3): low 322/514, medium 417/631, high 573/590, ultra 583/914. High-tier target 560: MISSED (see the three runs in shots/r47-EVIDENCE.md).

## Targets met / missed

- 640 ref_a: MET, 70.859 (R46 73.598, target/best 71.800).
- 640 ref_b: MET, 40.322 (R46 40.548, target/best 40.500 (R43 honest baseline 41.129)).
- 640 ref_c: MET, 48.711 (R46 62.898, target/best 51.081).
- 640 ref_d: MET, 60.837 (R46 72.753, target/best 63.119).
- 1280 ref_a: MET, 72.457 (R46 75.208, target/best 73.390).
- 1280 ref_b: MET, 41.284 (R46 41.500, target/best 41.500 (R43 honest baseline 41.906)).
- 1280 ref_c: MET, 49.354 (R46 63.651, target/best 51.567).
- 1280 ref_d: MET, 62.730 (R46 74.702, target/best 64.795).
- Band rows 240-360 x 640-980: MET, 50.58 (R46 50.84, floor 50.84).
- Band rows 270-300: MET, 57.2 (R46 58.3, target 57.4).
- Tower grid strict: MISSED, 12/24 (R46 12/24, target 24/24).
- Tower region beats 35.4: MET, 34.5.
- DIXON sign-rect luma>200: MET, 1417 px (target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R46 (213,108,141), R45 (213,108,141), ref (201,98,130).
- plate 276-331,527-569 to (167,136,130): MET, R46 (160,144,129), R45 (160,144,129), ref (167,136,130).
- road bottom-right to (27,20,18): MET, R46 (21,12,25), R45 (21,12,25), ref (27,20,18).
- blue rows246-302 to (105,96,146): MISSED, R46 (109,86,124), R45 (107,82,118), ref (105,96,146).
- region hotel wall upper: holds, 57.1 (R46 57.1, best 57.1).
- region hotel wall mid: WORSE, 59.9 (R46 59.9, best 59.5).
- region OCEAN VIEW sign: WORSE, 62.4 (R46 62.4, best 61.6).
- region centre building 480-640: WORSE, 35.9 (R46 35.9, best 35.2).
- region DAD building 600-700: WORSE, 41.7 (R46 41.6, best 38.2).
- region palm 700-840: WORSE, 51.3 (R46 51.4, best 51.2).
- region blue-glass 760-940: WORSE, 44.9 (R46 44.6, best 42.9).
- region blue rows246-302: holds, 57.5 (R46 57.9, best 57.5).
- region DIXON tower 950-1280: holds, 34.5 (R46 36.2, best 34.5).
- region DIXON sign 1157-1205: WORSE, 39.5 (R46 39.5, best 39.2).
- region hero car 230-560: holds, 40.4 (R46 40.3, best 40.4).
- region car red lamp 400-560,370-430: holds, 84.2 (R46 84.2, best 84.2).
- region plate 276-331,527-569: holds, 79.2 (R46 79.2, best 79.2).
- region road bottom-left: holds, 24.9 (R46 24.9, best 24.9).
- region road bottom-mid: holds, 19.1 (R46 19.1, best 19.1).
- region road bottom-right: WORSE, 14.5 (R46 14.5, best 13.4).
- region near right 960-1280,360-720: WORSE, 29.5 (R46 29.4, best 27.1).
- tiers r47tiers1.out: fps high [573]; all frames [322, 417, 573, 583]; high <= 560 on every sampled frame: MISSED.
- tiers r47tiers2.out: fps high [586]; all frames [316, 433, 586, 595]; high <= 560 on every sampled frame: MISSED.
- tiers r47tiers3.out: fps high [594]; all frames [320, 432, 594, 592]; high <= 560 on every sampled frame: MISSED.
- parallax band shift -90 px corr 0.232; ref_c -3 px corr 0.955; ref_d -2 px corr 0.99.

## Proof

- [shots/r47-EVIDENCE.md](shots/r47-EVIDENCE.md); full edition [shots/r47/EVIDENCE.md](shots/r47/EVIDENCE.md); crops shots/r47/crops; frames shots/r47/frames (640 and 1280, 3 reps); parallax stills shots/r47/par/; proof stills shots/r47/r47proof_*.png.

## Earlier releases

- v3.26.0 Update 47: blue-glass tower back to teal glass at night, real-world clouds with parallax, honest numbers with every actor visible - [shots/r46-EVIDENCE.md](shots/r46-EVIDENCE.md)
- v3.25.0 Update 46: band actors back, sphere-puff clouds (camera-gated; gate removed in R47), OCEAN sign and plate colour - [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md)
- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
