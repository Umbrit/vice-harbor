# Vice Harbor

Vice Harbor v3.26.0 - Update 47. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 46 / Update 47 - blue-glass tower fixed at the source, real-world clouds with parallax, honest numbers with every actor visible

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no car clone, no fitted scaling, no matte card, no camera-locked or screen-locked content, no hidden lights, no hidden bodies.

- **Blue-glass tower (`public/round26.js`)**: `condoTick` swapped the r18-condo tower from teal glass to pale concrete whenever the dusk weight was below 0.5, which depended on the previous view; in the ref_b night view the tower rendered as a cream wall (region MAD 52.0 in R45). It now keeps teal glass at night. Region MAD **44.6** (R45 52.0, best 42.9).
- **Clouds are real world content (`public/round35.js`)**: the camera-eye gate and the palm hiding of R44/R45 are removed. Both cloud decks (`r44-clouds-c`, `r44-clouds-d`) and the bayfront hotels stay for every camera and parallax with it: band profile shift **-90 px** (corr 0.252), ref_c cloud layer **-3 px** (corr 0.955), ref_d cloud layer **-3 px** (corr 0.611) for a 1.0 m lateral move.
- **Colour at the owning materials (`public/round39.js`, `public/round35.js`, `public/round32.js`)**: R44 OCEAN sign texture restored and dimmed uniformly at the sign material ((213,108,141), target 201,98,130; MAD 62.4, best 61.6); R45 lens material change reverted to R44 values and the blue lights made bluer (blue rows (107,82,118), target 105,96,146); plate material back to R44 ((160,144,129), target 167,136,130, MAD 79.2).
- **Deterministic harness (`public/round21.js`)**: 700 ms time settle after `setTime` in `view()`; all four pairs re-rendered at 640 and 1280 from final code, 3 reps, spread in `shots/r46/numbers.json`. Reps agree to about 0.01-0.05 MAD.
- **Band**: **50.84** (R45 51.09: MET, new best); rows 270-300 **58.3** (target 57.4: MISSED).

## Numbers (deterministic harness, 3 reps; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d | ref_a target | ref_b target | ref_c target | ref_d target |
|---|---|---|---|---|---|---|---|---|
| 640 | 73.598 | **40.548** | 62.898 | 72.753 | 71.800 | 40.500 | 51.081 | 63.119 |
| 1280 | 75.208 | **41.500** | 63.651 | 74.702 | 73.390 | 41.906 | 51.567 | 64.795 |

Honest ref_b line (R43, every actor visible): 640 41.129, 1280 41.906. R44 hidden-actor values are struck off.

Draw calls (run 1 of 3): low 313/514, medium 425/631, high 586/590, ultra 591/914. High-tier target 560: see the three runs in shots/r46-EVIDENCE.md.

## Targets met / missed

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
- region hotel wall upper: holds, 57.1 (R45 57.1, best 57.1).
- region hotel wall mid: WORSE, 59.9 (R45 60.9, best 59.5).
- region OCEAN VIEW sign: WORSE, 62.4 (R45 63.9, best 61.6).
- region centre building 480-640: WORSE, 35.9 (R45 35.9, best 35.2).
- region DAD building 600-700: WORSE, 41.6 (R45 41.6, best 38.2).
- region palm 700-840: WORSE, 51.4 (R45 51.9, best 51.2).
- region blue-glass 760-940: WORSE, 44.6 (R45 52.0, best 42.9).
- region blue rows246-302: holds, 57.9 (R45 58.2, best 58.9).
- region DIXON tower 950-1280: WORSE, 36.2 (R45 36.1, best 35.4).
- region DIXON sign 1157-1205: WORSE, 39.5 (R45 39.5, best 39.2).
- region hero car 230-560: holds, 40.3 (R45 40.0, best 40.4).
- region car red lamp 400-560,370-430: holds, 84.2 (R45 84.2, best 84.2).
- region plate 276-331,527-569: holds, 79.2 (R45 79.3, best 79.2).
- region road bottom-left: holds, 24.9 (R45 24.9, best 24.9).
- region road bottom-mid: holds, 19.1 (R45 19.1, best 19.1).
- region road bottom-right: WORSE, 14.5 (R45 14.5, best 13.4).
- region near right 960-1280,360-720: WORSE, 29.4 (R45 29.4, best 27.1).
- tiers r46tiers1.out: fps high [586]; all frames [313, 425, 586, 591, 574, 558, 558, 554]; high <= 560 on every sampled frame: MISSED.
- tiers r46tiers2.out: fps high [584]; all frames [313, 417, 584, 581, 572, 560, 551, 538]; high <= 560 on every sampled frame: MISSED.
- tiers r46tiers3.out: fps high [581]; all frames [316, 420, 581, 584, 583, 581, 578, 577]; high <= 560 on every sampled frame: MISSED.
- parallax band shift -90 px corr 0.252; ref_c -3 px corr 0.955; ref_d -3 px corr 0.611.

## Proof

- [shots/r46-EVIDENCE.md](shots/r46-EVIDENCE.md); full edition [shots/r46/EVIDENCE.md](shots/r46/EVIDENCE.md); crops shots/r46/crops; frames shots/r46/frames (640 and 1280, 3 reps); parallax stills shots/r46/par/; proof stills shots/r46/r46proof_*.png.

## Earlier releases

- v3.25.0 Update 46: band actors back, sphere-puff clouds (camera-gated; gate removed in R46), OCEAN sign and plate colour - [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md)
- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
