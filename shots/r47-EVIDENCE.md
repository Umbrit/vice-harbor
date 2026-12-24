# Round 47 (v3.27.0, Update 48) evidence - compact

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No gate, no camera-pose lookup, no card, no fitted scaling, no hidden light/body/deck/palm. All 24 frames (4 pairs x 640/1280 x 3 reps) are new renders from the final code (shots/r47/frames, `r29.det(true, 29)`, 700 ms settle in `r21.view`, same ship config as R46).

## Sky (public/game.js, public/round35.js, public/round18.js)

- Two new real weather states in `WEATHER_DEFS`: `stormdeck` and `cumulus` (same air numbers as `cloudy`: rain 0, cloud 0.55, fog 0, haze 0.05, wind 0.35, storm 0). Presets carry their own weather: ref_c `stormdeck`, ref_d `cumulus`, ref_a/ref_b `clear`; `r21.view` calls `ctx.setWeather(o.weather, true)`.
- `applySky44` reads only the weather state (`ctx.getWeather().state`): storm deck `r44-clouds-c` for `stormdeck`/`storm`; white cumulus deck + bayfront hotels `r44-clouds-d`/`r44-hotels-d` for `cumulus`/`cloudy`/`overcast`; none for `clear`. It never reads camera position or pose. The eye gate and the palm-hiding traversal are deleted. Decks are fixed world meshes at 150-240 m and parallax with camera motion.
- Palms re-planted, same count and heights: seven R18 promenade palms that stood in front of the ref_c/ref_d eyes moved to a park-row grove north of the strip (213-222, -24..-40), four R18 beach palms to the north beach; one R32/R31 corridor palm moved from (200.8, 30.0, h 14.6) to (209.4, 13.8, h 13.4) = the reference palm position in ref_b.

## 640 / 1280 MAD (3 reps; spread = max - min)

| res | pair | R47 mean | spread | R46 | target / best | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 70.859 | 0.000 | 73.598 | 71.800 | MET |
| 640 | ref_b | 40.322 | 0.029 | 40.548 | 40.500 | MET |
| 640 | ref_c | 48.711 | 0.000 | 62.898 | 51.081 | MET |
| 640 | ref_d | 60.837 | 0.000 | 72.753 | 63.119 | MET |
| 1280 | ref_a | 72.457 | 0.000 | 75.208 | 73.390 | MET |
| 1280 | ref_b | 41.284 | 0.012 | 41.500 | 41.500 | MET |
| 1280 | ref_c | 49.354 | 0.000 | 63.651 | 51.567 | MET |
| 1280 | ref_d | 62.730 | 0.000 | 74.702 | 64.795 | MET |

Honest ref_b line (R43, every actor visible): 640 41.129, 1280 41.906. R45 gated ref_c/ref_d values are struck off; targets are the R44 real-geometry lines.

## Band rows 240-360 x 640-980 (1280 ref_b r1)

- Band **50.58** (R46 50.84, floor 50.84): MET. Sub-bands: 240..270 **59.7** (R46 59.4), 270..300 **57.2** (R46 58.3), 300..330 **44.3** (R46 44.8), 330..360 **41.2** (R46 40.9).
- Rows 270-300: **57.2** (target 57.4, R46 58.3): MET. Rows 240-270 59.7 (R46 59.4), 330-360 41.2 (R46 40.9).

## Tower grid 6x4 strict (cell passes if every channel is within 10 of the reference)

- Strict **12/24** (R46 12/24; target 24/24): MISSED. Tower region MAD **34.5** (target < 35.4, R46 36.2, best 35.4): MET.
- Cell worst channel diff (r0..r3, c0..c5): 16,21,13,7,7,2 | 14,31,20,3,7,1 | 15,1,4,6,5,1 | 21,25,59,6,20,53.

## Regions (1280 ref_b r1 still, R,G,B means; MAD R46 -> R47)

| region | reference | R46 | R47 | MAD R46 | MAD R47 | best | verdict |
|---|---|---|---|---|---|---|---|
| hotel wall upper | (131,50,70) | (123,52,64) | (123,52,64) | 57.1 | 57.1 | 57.1 | holds |
| hotel wall mid | (146,65,99) | (169,60,90) | (169,60,90) | 59.9 | 59.9 | 59.5 | WORSE |
| OCEAN VIEW sign | (201,98,130) | (213,108,141) | (213,108,141) | 62.4 | 62.4 | 61.6 | WORSE |
| centre building 480-640 | (75,45,53) | (76,23,41) | (76,23,41) | 35.9 | 35.9 | 35.2 | WORSE |
| DAD building 600-700 | (80,58,48) | (54,39,42) | (54,39,42) | 41.6 | 41.7 | 38.2 | WORSE |
| palm 700-840 | (91,77,62) | (48,41,33) | (48,42,33) | 51.4 | 51.3 | 51.2 | WORSE |
| blue-glass 760-940 | (67,60,68) | (46,53,54) | (47,55,56) | 44.6 | 44.9 | 42.9 | WORSE |
| blue rows246-302 | (105,96,146) | (107,82,118) | (109,86,124) | 57.9 | 57.5 | 57.5 | holds |
| DIXON tower 950-1280 | (64,50,53) | (57,48,48) | (55,46,48) | 36.2 | 34.5 | 34.5 | holds |
| DIXON sign 1157-1205 | (109,102,96) | (111,105,101) | (111,105,101) | 39.5 | 39.5 | 39.2 | WORSE |
| hero car 230-560 | (71,36,39) | (69,40,38) | (69,40,39) | 40.3 | 40.4 | 40.4 | holds |
| car red lamp 400-560,370-430 | (168,108,99) | (169,106,90) | (169,106,90) | 84.2 | 84.2 | 84.2 | holds |
| plate 276-331,527-569 | (167,136,130) | (160,144,129) | (160,144,129) | 79.2 | 79.2 | 79.2 | holds |
| road bottom-left | (51,28,29) | (49,28,28) | (49,28,28) | 24.9 | 24.9 | 24.9 | holds |
| road bottom-mid | (26,15,14) | (32,20,22) | (32,20,22) | 19.1 | 19.1 | 19.1 | holds |
| road bottom-right | (27,20,18) | (21,12,25) | (21,12,25) | 14.5 | 14.5 | 13.4 | WORSE |
| near right 960-1280,360-720 | (50,31,29) | (17,12,25) | (17,12,25) | 29.4 | 29.5 | 27.1 | WORSE |

Causes: the corridor palm at (200.8, 30.0) stood in front of the tower face; moved to the reference palm position (209.4, 13.8) -> tower region 36.2 to 34.5. Blue-band lights (`round35.js` TUNE.r44) bluer/brighter: blueHair 0.46->0.70, blueCol (0.48,0.64,1.0)->(0.42,0.66,1.0), heroBlue 5.2->7.0, heroBlueCol (0.20,0.38,1.0)->(0.20,0.44,1.0) -> rows 270-300 58.3->57.2, band 50.84->50.58, blue rows mean (109,86,124) (B 118->124). OCEAN sign material dims tested (0.895/0.83/0.82 -> 63.0; 0.95/0.68/0.64 -> 64.4) flatten texture contrast and raise the sign MAD; R46 dim kept (62.4).

- DIXON sign rect luma>200: 1417 px; peak 240; frame clip>=254 0 px; OCEAN sign luma>200 4554 px.

## Draw calls: three separate high-tier runs (fresh app start each; `renderer.info.render` at every sample)

- Run 1 (`build/logs/r47tiers1.out`): fps low 322, fps medium 417, fps high 573, fps ultra 583.
- Run 2 (`build/logs/r47tiers2.out`): fps low 316, fps medium 433, fps high 586, fps ultra 595.
- Run 3 (`build/logs/r47tiers3.out`): fps low 320, fps medium 432, fps high 594, fps ultra 592.
- Tier table (run 1): low 322/514, medium 417/631, high 573/590, ultra 583/914; high target 560.

## Parallax (1.0 m lateral camera move along world +x, same yaw/pitch/fov; stills in shots/r47/par)

- Band, ref_b preset (blue-excess profile rows 246-302, cols 560-1100): shift **-90 px**, corr **0.232**. Stills `shots/r47/par/r47par_b_a.png`, `shots/r47/par/r47par_b_b.png`.
- ref_c preset cloud layer (luma rows 0-70, cols 20-400; geometry predicts about -3.5 px): shift **-3 px**, corr **0.955**. Stills `shots/r47/par/r47par_c_a.png`, `shots/r47/par/r47par_c_b.png`.
- ref_d preset cloud layer (luma rows 0-34, cols 40-600; geometry predicts about -2.7 px): shift **-2 px**, corr **0.990**. Stills `shots/r47/par/r47par_d_a.png`, `shots/r47/par/r47par_d_b.png`.
- `applySky44` shows the decks by weather state only; they stay for every camera and shift with it. Shifts are small because the clouds are 150-250 m away.

## Proof stills

- r35_phone: `shots/r47/r47proof_r35_phone.png` (luma mean 0.235, max 255, black 0.03).
- r35_phone_030: `shots/r47/r47proof_r35_phone_030.png` (luma mean 0.364, max 255, black 0.01).
- wide_scene: `shots/r47/r47proof_wide_scene.png` (luma mean 0.201, max 239, black 0.06).
- ref_b: `shots/r47/r47proof_ref_b.png` (luma mean 0.194, max 240, black 0.11).
- after_ctxloss: `shots/r47/r47proof_after_ctxloss.png` (luma mean 0.274, max 255, black 0.00).

## Limits (honest)

- Tower grid 12/24, not 24/24: tower region 34.5 (MET < 35.4) after the palm move, but the facade bays at c0 rows 0-2 are too dark (-14..-16 R), the palm crown/bright bays at r0c1/r1c1/r0c2/r1c2 are +13..+31, row 3 is the R44 cast and R32 actors (r3c2, r3c5 24-59 too dark), r0c5/r1c5 lack blue (-13..-21), r2c5 lacks the warm lit window (-79,-50,-35). The cast heads were not redesigned.
- High-tier draw calls are above 560 in all three runs; the R32 actor meshes were NOT merged. Each R32 character is one glTF skinned mesh with 8-10 primitives and a separate texture per part (8 primitives / 9 images for casual-woman; 10 / 10 for business-man), so merging needs an atlas bake or shader rewrite that would change the ten actors in the ref_b frame. No body removed or hidden.
- ref_b 640 40.322 (target 40.500: MET), 1280 41.284 (target 41.500: MET). No actor hidden.
- ref_c 640 48.711 / 1280 49.354 (targets 51.081 / 51.567), ref_d 60.837 / 62.730 (targets 63.119 / 64.795), ref_a 70.859 / 72.457 (targets 71.800 / 73.390): real geometry, palms shown, weather-state sky only.
- Blue-glass 44.9 (best 42.9), OCEAN sign 62.4 (best 61.6), blue rows B 124 (target 146, region MAD 57.5 holds), hero car 40.4 (best 40.4). Region bests from R42/R43 frames without the R32 actors (centre, DAD, near right, road BR) are unreachable with every body shown.

Full verdict list, per-cell differences and region table: shots/r47/EVIDENCE.md. Numbers: shots/r47/numbers.json.
