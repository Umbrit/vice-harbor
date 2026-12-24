# Round 46 (v3.26.0, Update 47) evidence - compact

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no car clone, no fitted scaling, no matte card, no camera-locked or screen-locked content, no hidden light, no hidden body. All four pairs at 640 and 1280 are new frames from the final code (`shots/r46/frames`, 3 reps, `r29.det(true, 29)`, 700 ms time settle in `r21.view`). Full edition: `shots/r46/EVIDENCE.md`.

## 640 / 1280 MAD (3 reps; spread = max - min)

| res | pair | R46 mean | spread | R45 | target / best | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 73.598 | 0.000 | 71.821 | 71.800 | MISSED |
| 640 | ref_b | 40.548 | 0.013 | 40.922 | 40.500 | MISSED |
| 640 | ref_c | 62.898 | 0.000 | 49.042 | 51.081 | MISSED |
| 640 | ref_d | 72.753 | 0.000 | 61.153 | 63.119 | MISSED |
| 1280 | ref_a | 75.208 | 0.000 | 73.422 | 73.390 | MISSED |
| 1280 | ref_b | 41.500 | 0.023 | 41.905 | 41.906 | MET |
| 1280 | ref_c | 63.651 | 0.000 | 49.508 | 51.567 | MISSED |
| 1280 | ref_d | 74.702 | 0.000 | 62.971 | 64.795 | MISSED |

Honest ref_b line (R43, every actor visible): 640 41.129, 1280 41.906. R44 hidden-actor values are struck off.

## Band rows 240-360 x 640-980 (1280 ref_b r1)

- Band **50.84** (R45 51.09, best 51.09): MET, new best. Sub-bands: 240..270 **59.4** (R45 59.4), 270..300 **58.3** (R45 58.9), 300..330 **44.8** (R45 45.0), 330..360 **40.9** (R45 41.0).
- Rows 270-300: **58.3** (target 57.4, R45 58.9): MISSED.

## Tower grid 6x4 strict

- Strict **12/24** (R45 12/24; target 24/24): MISSED. Tower region MAD **36.2** (target < 35.4): MISSED.
- Cell worst channel diff (r0..r3, c0..c5): 55,29,13,7,7,5 | 16,31,20,3,7,0 | 15,1,4,7,8,1 | 29,26,59,7,19,53. Pass needs <= 10 in every channel.

## Regions (1280 ref_b r1 still, R,G,B means; MAD R45 -> R46)

| region | reference | R45 | R46 | MAD R45 | MAD R46 | best | verdict |
|---|---|---|---|---|---|---|---|
| hotel wall upper | (131,50,70) | (123,52,64) | (123,52,64) | 57.1 | 57.1 | 57.1 | holds |
| hotel wall mid | (146,65,99) | (170,55,85) | (169,60,90) | 60.9 | 59.9 | 59.5 | WORSE |
| OCEAN VIEW sign | (201,98,130) | (214,98,131) | (213,108,141) | 63.9 | 62.4 | 61.6 | WORSE |
| centre building 480-640 | (75,45,53) | (76,23,41) | (76,23,41) | 35.9 | 35.9 | 35.2 | WORSE |
| DAD building 600-700 | (80,58,48) | (54,39,42) | (54,39,42) | 41.6 | 41.6 | 38.2 | WORSE |
| palm 700-840 | (91,77,62) | (50,42,32) | (48,41,33) | 51.9 | 51.4 | 51.2 | WORSE |
| blue-glass 760-940 | (67,60,68) | (64,64,56) | (46,53,54) | 52.0 | 44.6 | 42.9 | WORSE |
| blue rows246-302 | (105,96,146) | (109,83,118) | (107,82,118) | 58.2 | 57.9 | 58.9 | holds |
| DIXON tower 950-1280 | (64,50,53) | (57,48,47) | (57,48,48) | 36.1 | 36.2 | 35.4 | WORSE |
| DIXON sign 1157-1205 | (109,102,96) | (111,105,101) | (111,105,101) | 39.5 | 39.5 | 39.2 | WORSE |
| hero car 230-560 | (71,36,39) | (68,40,38) | (69,40,38) | 40.0 | 40.3 | 40.4 | holds |
| car red lamp 400-560,370-430 | (168,108,99) | (169,106,90) | (169,106,90) | 84.2 | 84.2 | 84.2 | holds |
| plate 276-331,527-569 | (167,136,130) | (161,143,129) | (160,144,129) | 79.3 | 79.2 | 79.2 | holds |
| road bottom-left | (51,28,29) | (49,28,28) | (49,28,28) | 24.9 | 24.9 | 24.9 | holds |
| road bottom-mid | (26,15,14) | (32,20,22) | (32,20,22) | 19.1 | 19.1 | 19.1 | holds |
| road bottom-right | (27,20,18) | (21,12,25) | (21,12,25) | 14.5 | 14.5 | 13.4 | WORSE |
| near right 960-1280,360-720 | (50,31,29) | (17,12,25) | (17,12,25) | 29.4 | 29.4 | 27.1 | WORSE |

Causes: blue-glass 760-940: `condoTick` in `public/round26.js` swapped the r18-condo tower to pale concrete when `duskW < 0.5`, and dusk weight depended on the previous view; at night the tower was a cream wall. Now teal glass at night (`duskW >= 0.5 || env.night >= 0.5`). OCEAN sign: R44 texture restored, uniform 0.95/0.88/0.87 dim at the sign material. Blue rows: lens change reverted, blue lights retuned. Plate: material colour reverted to R44. Palm: tower left edge sits in the palm box (px 749-839). Tower and DIXON sign boxes: no content change (diff R46 vs R45: tower 0.30, sign 0.00). Centre, DAD, near right, road BR: the R32 actors (sitBoot, sitBonnet, bag, swim1, swim2) are visible; the best-ever values came from R42/R43 frames without those bodies.

## Colour rows (1280 ref_b r1 still)

- OCEAN VIEW sign: ref (201,98,130), R45 (214,98,131), R46 (213,108,141); target (201,98,130).
- blue rows246-302: ref (105,96,146), R45 (109,83,118), R46 (107,82,118); target (105,96,146).
- road bottom-right: ref (27,20,18), R45 (21,12,25), R46 (21,12,25); target (27,20,18).
- plate 276-331,527-569: ref (167,136,130), R45 (161,143,129), R46 (160,144,129); target (167,136,130).
- DIXON sign rect luma>200: 1417 px; peak 240; frame clip>=254 0 px; OCEAN sign luma>200 4554 px.

## Draw calls: three separate high-tier runs (fresh app start each; `renderer.info.render` at every sample)

- Run 1 (`build/logs/r46tiers1.out`): fps low 313, fps medium 425, fps high 586, fps ultra 591, attr probe_all 574, attr probe_r35off 558, attr probe_r34cpu_card 558, attr probe_r35on 554.
- Run 2 (`build/logs/r46tiers2.out`): fps low 313, fps medium 417, fps high 584, fps ultra 581, attr probe_all 572, attr probe_r35off 560, attr probe_r34cpu_card 551, attr probe_r35on 538.
- Run 3 (`build/logs/r46tiers3.out`): fps low 316, fps medium 420, fps high 581, fps ultra 584, attr probe_all 583, attr probe_r35off 581, attr probe_r34cpu_card 578, attr probe_r35on 577.
- Tier table (run 1): low 313/514, medium 425/631, high 586/590, ultra 591/914; high target 560.

## Parallax (1.0 m lateral camera move along world +x, same yaw/pitch/fov; stills in shots/r46/par)

- Band, ref_b preset (blue-excess profile rows 246-302, cols 560-1100): shift **-90 px**, corr **0.252**. Stills `shots/r46/par/r46par_b_a.png`, `shots/r46/par/r46par_b_b.png`.
- ref_c preset cloud layer (luma profile rows 0-70, cols 20-400, sky only; geometry predicts about -3.5 px): shift **-3 px**, corr **0.955**. Stills `shots/r46/par/r46par_c_a.png`, `shots/r46/par/r46par_c_b.png`.
- ref_d preset cloud layer (luma profile rows 0-34, cols 40-600, sky only; geometry predicts about -2.7 px): shift **-3 px**, corr **0.611**. Stills `shots/r46/par/r46par_d_a.png`, `shots/r46/par/r46par_d_b.png`.
- The cloud decks (`r44-clouds-c`, `r44-clouds-d`) and bayfront hotels (`r44-hotels-d`) are fixed world meshes. The eye gate and palm hiding are removed (`public/round35.js applySky44`); the sky stays for every camera and shifts with it. Shifts are small because the clouds are 150-250 m away.

## Proof stills

- r35_phone: `shots/r46/r46proof_r35_phone.png` (luma mean 0.233, max 255, black 0.03).
- r35_phone_030: `shots/r46/r46proof_r35_phone_030.png` (luma mean 0.358, max 255, black 0.01).
- wide_scene: `shots/r46/r46proof_wide_scene.png` (luma mean 0.203, max 235, black 0.06).
- ref_b: `shots/r46/r46proof_ref_b.png` (luma mean 0.193, max 240, black 0.11).
- after_ctxloss: `shots/r46/r46proof_after_ctxloss.png` (luma mean 0.273, max 255, black 0.00).

## Limits (honest)

- ref_b 640 40.548 (target 40.500; R45 40.922; R43 line 41.129), 1280 41.500 (MET vs 41.906). No actor is hidden.
- ref_c and ref_d are worse than R45 because the gate is gone: R45 showed one cloud deck per preset eye and hid the palms; now both decks, the hotels and the palms are always visible. ref_c 62.898 / 63.651, ref_d 72.753 / 74.702 (640 / 1280), R45-gated 49.042 / 49.508 and 61.153 / 62.971. ref_a 73.598 / 75.208 (R45 71.821 / 73.422): the ref_d deck and hotels now show in its top-right sky gap. These are the real-geometry numbers.
- Tower grid 12/24; palm, blade and middle bays not moved. Rows 270-300 58.3 (target 57.4).
- Blue rows: B stayed 118 (target 146), G 82 (target 96); the light retune moved R and G only. OCEAN sign: R stayed 213, G/B lowered (target 201,98,130). Plate (160,144,129) within +-10 of (167,136,130); road BR (21,12,25) unchanged.
- High-tier draw calls are above 560 in all three runs; the R32 actor meshes were not merged in this round.

## Verdict

- 640 ref_a: MISSED, 73.598 (R45 71.821, target/best 71.800).
- 640 ref_b: MISSED, 40.548 (R45 40.922, target/best 40.500 (R43 honest baseline 41.129)).
- 640 ref_c: MISSED, 62.898 (R45 49.042, target/best 51.081).
- 640 ref_d: MISSED, 72.753 (R45 61.153, target/best 63.119).
- 1280 ref_a: MISSED, 75.208 (R45 73.422, target/best 73.390).
- 1280 ref_b: MET, 41.500 (R45 41.905, target/best 41.906 (R43 honest baseline 41.906)).
- 1280 ref_c: MISSED, 63.651 (R45 49.508, target/best 51.567).
- 1280 ref_d: MISSED, 74.702 (R45 62.971, target/best 64.795).
- Band rows 240-360 x 640-980: MET, 50.84 (R45 51.09, best 51.09).
- Band rows 270-300: MISSED, 58.3 (R45 58.9, target 57.4).
- Tower grid strict: MISSED, 12/24 (R45 12/24, target 24/24).
- Tower region beats 35.4: MISSED, 36.2.
- DIXON sign-rect luma>200: MET, 1417 px (target 1300-1500); clip>=254 0 px (target 0); max luma 240.
- OCEAN VIEW sign to (201,98,130): MISSED, R46 (213,108,141), R45 (214,98,131), ref (201,98,130).
- plate 276-331,527-569 to (167,136,130): MET, R46 (160,144,129), R45 (161,143,129), ref (167,136,130).
- road bottom-right to (27,20,18): MET, R46 (21,12,25), R45 (21,12,25), ref (27,20,18).
- blue rows246-302 to (105,96,146): MISSED, R46 (107,82,118), R45 (109,83,118), ref (105,96,146).
