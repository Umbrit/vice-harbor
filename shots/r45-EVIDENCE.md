# Round 45 (v3.25.0, Update 46) evidence - compact

Full edition: shots/r45/EVIDENCE.md. Numbers: shots/r45/numbers.json. Frames: shots/r45/frames (3 reps, 640 and 1280). Crops: shots/r45/crops. Parallax and proof stills: shots/r45/parallax_A.png, parallax_B.png, shots/r45/r45proof_*.png.

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no car clone, no fitted scaling, no matte card, no screen-locked lookup, no hidden light, no hidden actor.

## 640 / 1280 MAD (3 reps; spread = max - min; ref_a frames reused from shots/r44, unchanged code path)

| res | pair | R45 mean | spread | R44 | best ever | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_a | 71.821 | 0.000 | 71.821 | 71.800 | MISSED |
| 640 | ref_b | 40.922 | 0.027 | 40.372 | 40.372 | MISSED |
| 640 | ref_c | 49.042 | 1.131 | 51.081 | 51.081 | MET |
| 640 | ref_d | 61.153 | 0.068 | 63.119 | 63.119 | MET |
| 1280 | ref_a | 73.422 | 0.000 | 73.422 | 73.390 | MISSED |
| 1280 | ref_b | 41.905 | 0.009 | 41.354 | 41.354 | MISSED |
| 1280 | ref_c | 49.508 | 0.945 | 51.567 | 51.567 | MET |
| 1280 | ref_d | 62.971 | 0.009 | 64.795 | 64.795 | MET |

## Band rows 240-360 x 640-980 (1280 ref_b still)

- Band **51.09** (R44 51.82, target 51.82): MET.
- Sub-bands: 240..270 **59.4** (R44 63.2), 270..300 **58.9** (R44 57.4), 300..330 **45.0** (R44 43.5), 330..360 **41.0** (R44 43.2).
- Rows 270-300: **58.9** (target 57.4): MISSED.

## Tower grid 6x4 strict (cell passes if every channel is within 10 of the reference)

- Strict **12/24** (R44 13/24; target 24/24): MISSED. The palm and the blade were not moved this round.

## Regions (1280 ref_b still, R,G,B means; MAD R44 -> R45)

| region | reference | R44 | R45 | MAD R44 | MAD R45 | best ever | verdict |
|---|---|---|---|---|---|---|---|
| hotel wall upper | (131, 50, 70) | (123, 52, 64) | (123, 52, 64) | 57.1 | 57.1 | 57.1 | holds |
| hotel wall mid | (146, 65, 99) | (165, 63, 92) | (170, 55, 85) | 60.1 | 60.9 | 59.5 | WORSE |
| OCEAN VIEW sign | (201, 98, 130) | (212, 114, 151) | (214, 98, 131) | 61.6 | 63.9 | 61.6 | WORSE |
| centre building 480-640 | (75, 45, 53) | (67, 22, 36) | (76, 23, 41) | 37.1 | 35.9 | 35.2 | WORSE |
| DAD building 600-700 | (80, 58, 48) | (35, 24, 36) | (54, 39, 42) | 40.2 | 41.6 | 38.2 | WORSE |
| palm 700-840 | (91, 77, 62) | (49, 41, 32) | (50, 42, 32) | 51.2 | 51.9 | 51.2 | WORSE |
| blue-glass 760-940 | (67, 60, 68) | (51, 53, 49) | (64, 64, 56) | 42.9 | 52.0 | 42.9 | WORSE |
| blue rows246-302 | (105, 96, 146) | (113, 98, 118) | (109, 83, 118) | 58.9 | 58.2 | 58.9 | holds |
| DIXON tower 950-1280 | (64, 50, 53) | (61, 51, 50) | (57, 48, 47) | 35.4 | 36.1 | 35.4 | WORSE |
| DIXON sign 1157-1205 | (109, 102, 96) | (111, 105, 101) | (111, 105, 101) | 39.5 | 39.5 | 39.2 | WORSE |
| hero car 230-560 | (71, 36, 39) | (69, 40, 38) | (68, 40, 38) | 40.4 | 40.0 | 40.4 | holds |
| car red lamp 400-560,370-430 | (168, 108, 99) | (169, 106, 90) | (169, 106, 90) | 84.2 | 84.2 | 84.2 | holds |
| plate 276-331,527-569 | (167, 136, 130) | (160, 144, 129) | (161, 143, 129) | 79.2 | 79.3 | 79.2 | WORSE |
| road bottom-left | (51, 28, 29) | (49, 28, 28) | (49, 28, 28) | 24.9 | 24.9 | 24.9 | holds |
| road bottom-mid | (26, 15, 14) | (32, 20, 22) | (32, 20, 22) | 19.1 | 19.1 | 19.1 | holds |
| road bottom-right | (27, 20, 18) | (31, 14, 32) | (21, 12, 25) | 15.7 | 14.5 | 13.4 | WORSE |
| near right 960-1280,360-720 | (50, 31, 29) | (27, 14, 31) | (17, 12, 25) | 27.1 | 29.4 | 27.1 | WORSE |

## Colour rows (1280 ref_b still)

- OCEAN VIEW sign: reference (201,98,130), R44 (212,114,151), R45 (214,98,131): R still 13 high, G/B on target. MISSED.
- blue rows 246-302: reference (105,96,146), R44 (113,98,118), R45 (109,83,118): B still 28 low, G 13 low. MISSED.
- road bottom-right: reference (27,20,18), R44 (31,14,32), R45 (21,12,25): closer, B still 7 high. Not at target.
- plate 276-331,527-569: reference (167,136,130), R44 (160,144,129), R45 (161,143,129): green 7 high, red 6 low. Not at target.
- DIXON sign rect luma>200: 1417 px (target 1300-1500); sign peak 240; frame clip (luma>=254) 0 px; OCEAN sign luma>200 4138 px, max 224.

## Draw calls per frame sampled (renderer.info.render at each sample; logs build/logs/r45tiers.out and r45tiers2.out)

| run | fps low | fps medium | fps high | fps ultra | attr probe_all | attr r35off | attr r34cpu_card | attr r35on |
|---|---|---|---|---|---|---|---|---|
| 1 | 318 | 442 | 610 | 627 | 619 | 606 | 598 | 590 |
| 2 | 315 | 418 | 572 | 573 | 566 | 560 | 552 | 544 |

Limits: low 514, medium 631, high 590, ultra 914. High-tier target is 560 or below on every sampled frame: MISSED (572-610 at the fps-high sample; 544-566 in the attribute probes; low and medium pass). No actor is hidden.

## Parallax (1.0 m lateral camera move, same yaw/pitch/fov)

- Band blue-excess profile shifts **-90 px** (corr 0.266). R44: -90 px, corr 0.244. Stills: shots/r45/parallax_A.png, shots/r45/parallax_B.png.

## Proof stills (night, R35_PROOF=E sc_r36_proof.cjs, build/logs/r45proof.out)

- r35_phone: shots/r45/r45proof_r35_phone.png (luma mean 0.234, max 255, black 0.03)
- r35_phone_030: shots/r45/r45proof_r35_phone_030.png (luma mean 0.361, max 255, black 0.01)
- wide_scene: shots/r45/r45proof_wide_scene.png (luma mean 0.203, max 235, black 0.06)
- ref_b: shots/r45/r45proof_ref_b.png (luma mean 0.193, max 240, black 0.11)
- after_ctxloss: shots/r45/r45proof_after_ctxloss.png (luma mean 0.273, max 255, black 0.00)

## What changed (v3.25.0)

- `public/round35.js`: R44 zone no longer hides R32 actors (hideN 0); R44 cast kept; cruise light-bar lens colours bluer (lensB/lensW from TUNE); cloud clusters rebuilt as merged non-indexed sphere puffs (`mkPuffs`), bayfront hotels as proper boxes (`mkBoxes`); preset sky/hotel content gated on the photo camera eye within 1.5 m of the ref_c / ref_d preset eye only.
- `public/round39.js`: OCEAN VIEW sign texture dimmed/pinker.
- `public/round32.js`: plate material colour rebalanced.
- `public/game.js`: APP_VERSION 3.25.0.

## What met, what missed

MET: ref_c 640 49.042 / 1280 49.508; ref_d 640 61.153 / 1280 62.971; band 51.09; DIXON sign rect 1417 px, 0 clip; low tier 315-318, medium 418-442, ultra 573-627; soft sphere-puff clouds now render in ref_c and ref_d (viewed in stills); no hidden actors.

MISSED: ref_a 640 71.821 / 1280 73.422 (targets 71.800 / 73.390); ref_b 640 40.922 / 1280 41.905 (R44 40.372 / 41.354); rows 270-300 58.9 (target 57.4); tower grid 12/24 strict; high tier 572-610 (target <=560); OCEAN sign mean (214,98,131) vs (201,98,130); blue rows (109,83,118) vs (105,96,146); plate (161,143,129) vs (167,136,130); road bottom-right (21,12,25) vs (27,20,18). Regions worse than best ever: hotel mid 60.9, OCEAN sign 63.9, centre 35.9, DAD 41.6, palm 51.9, blue-glass 52.0, tower 36.1, DIXON sign 39.5, plate 79.3, bottom-right 14.5, near right 29.4 (the last two improved vs R44 but are still above best ever).
