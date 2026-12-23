# Vice Harbor Round 40 (Update 41, v3.20.0) - ref_b looked at first, five regions worked one at a time

Camera: LOCKED, unchanged from R39. ref_b preset `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No lens group, no scaled clone, no 2D card, no screen-locked texture, no render-time fov override.

Workspace proof folder `shots/r40/`: EVIDENCE.md, REGION_TABLE.md, numbers.json, frames (r40aft{640,1280}_ship_ref_{a..d}_r{1,2,3}.png), crops (ref | R39 | R40 for tower, sign, ocean, car, road), cards (r40-numbers/regions/tower/band/proof.png), proof stills (r40proof_*.png).

## What the frames show (ref left | R39 render right), 1280 and 640
- DIXON tower: render is a dark wall with big bright orange windows; the reference is a mid-grey stone face (64,50,53) with a fine window grid. Dark crowns and heads cover the lower rows.
- DIXON blade sign: render letters are dull grey (61,64,67) on the dark board; reference is a lit white box with white letters.
- OCEAN VIEW sign: render is a black box with small pink letters; reference is large glowing pink-white letters directly on the pink wall.
- Hero car: render is one flat orange slab filling px 180-660 x 320-720; reference is a dark maroon boot lid with two red lamp clusters and a white plate.
- Road / lower right: render has a bright cream cube bottom right and dark purple left; reference has dark asphalt bottom-right, a lit left road and a blue-lit glass band at rows 246-302.

## Regions (1280 ref_b still r40p_h)

| region | reference | R39 | R40 | MAD R39 -> R40 |
|---|---|---|---|---|
| hotel wall upper | 131,50,70 | 119,59,82 | 119,57,81 | 60.0 -> 59.8 |
| hotel wall mid | 146,65,99 | 110,47,77 | 101,44,75 | 75.9 -> 73.2 |
| OCEAN VIEW sign | 201,98,130 | 110,35,69 | 111,44,82 | 95.0 -> 90.3 |
| centre building 480-640 | 75,45,53 | 76,23,39 | 69,22,31 | 35.2 -> 37.0 |
| DAD building 600-700 | 80,58,48 | 63,41,24 | 46,27,17 | 38.2 -> 37.5 |
| palm 700-840 | 91,77,62 | 50,41,25 | 49,41,25 | 52.0 -> 52.0 |
| blue-glass 760-940 | 67,60,68 | 46,48,41 | 46,48,41 | 43.8 -> 43.8 |
| DIXON tower 950-1280 | 64,50,53 | 43,36,35 | 45,38,36 | 38.1 -> 37.7 |
| DIXON sign 1157-1205 | 109,102,96 | 54,57,60 | 61,64,67 | 61.7 -> 57.3 |
| hero car 230-560 | 71,36,39 | 123,55,43 | 32,23,31 | 71.9 -> 44.1 |
| car red lamp 400-560,370-430 | 168,108,99 | 35,18,26 | 105,69,68 | 112.5 -> 83.0 |
| plate 276-331,527-569 | 167,136,130 | 136,16,24 | 0,3,8 | 93.8 -> 140.9 |
| blue rows246-302 | 105,96,146 | 82,56,64 | 57,46,39 | 77.8 -> 87.4 |
| road bottom-left | 51,28,29 | 29,22,27 | 11,12,19 | 27.3 -> 32.7 |
| road bottom-mid | 26,15,14 | 30,25,43 | 88,58,56 | 24.8 -> 49.7 |
| road bottom-right | 27,20,18 | 81,67,54 | 81,67,54 | 51.8 -> 51.8 |
| near right 960-1280,360-720 | 50,31,29 | 51,40,41 | 51,41,42 | 46.2 -> 46.3 |

## Attempts (probe stills at 1280: f = car move + sign/pink face + tower palette; g = + R36 blue wall on + OCEAN unlit material; h = f with OCEAN material restored, emissive 5.0)

| region | ref | R39 | f | g | h | verdict |
|---|---|---|---|---|---|---|
| DIXON tower 950-1280 | 64,50,53 | 43,36,35 | 45,38,36 | 45,38,36 | 45,38,36 | +2 mean, grid still 5/24 |
| DIXON sign 1157-1205 | 109,102,96 | 54,57,60 | 61,64,68 | 61,64,67 | 61,64,68 | luma>200 41 -> 85 -> 60; target missed |
| OCEAN VIEW sign | 201,98,130 | 110,35,69 | 109,42,80 | 80,38,65 | 111,44,82 | g reverted, h kept |
| hero car 230-560 | 71,36,39 | 123,55,43 | 32,23,31 | 32,23,31 | 32,23,31 | MAD 71.6 -> 44.1 kept |
| car red lamp | 168,108,99 | 35,18,26 | 105,69,68 | 105,69,68 | 105,69,68 | MAD 112.5 -> 83.0 kept |
| plate 276-331,527-569 | 167,136,130 | 136,16,24 | 0,3,8 | 0,3,8 | 0,3,8 | new rect shows boot lid |
| blue rows 246-302 | 76,94,176 | 22,24,30 | 22,24,30 | 5,12,59 | 22,24,30 | wall on worse, reverted |
| road bottom-left | 51,28,29 | 29,22,27 | 11,12,19 | 11,12,19 | 11,12,19 | car no longer covers it |
| road bottom-right | 27,20,18 | 81,67,54 | 81,67,54 | 81,67,54 | 81,67,54 | unchanged |
| band 640-980,240-360 | 96,82,122 | 68.48 | 76.2 | 76.7 | 76.2 | rose after the car move |
| whole frame MAD | - | 49.68 | 49.91 | 50.67 | 49.90 | h = final state (+ pool off) |

## Four pairs, deterministic harness (3 reps, tier high, SwiftShader)

| res | pair | R38 | R39 | R40 | spread | target | verdict |
|---|---|---|---|---|---|---|---|
| 640 | ref_a | 71.878 | 72.152 | 71.927 | 0.000 | <= 71.878 | MISSED |
| 640 | ref_b | 48.689 | 52.085 | 50.024 | 0.000 | <= 45.910 | MISSED |
| 640 | ref_c | 61.963 | 61.988 | 62.003 | 0.038 | <= 61.963 | MISSED |
| 640 | ref_d | 69.954 | 69.970 | 70.073 | 0.000 | <= 69.954 | MISSED |
| 1280 | ref_a | 73.485 | 73.707 | 73.390 | 0.000 | <= 73.485 | MET |
| 1280 | ref_b | 49.823 | 52.953 | 49.899 | 0.000 | <= 46.568 | MISSED |
| 1280 | ref_c | 62.396 | 62.447 | 62.434 | 0.055 | <= 62.396 | MISSED |
| 1280 | ref_d | 71.866 | 71.829 | 72.008 | 0.000 | <= 71.866 | MISSED |

## Band, tower, white, budget
- Band rows 240-360 x 640-980: **76.20** (R39 68.48, R38 69.00; target <= 52.79: MISSED). Sub-bands: 240..270 86.1 (R39 75.1), 270..300 89.5 (82.1), 300..330 68.2 (65.2), 330..360 61.0 (51.4).
- Rows 240-270 cause: the reference is bright pink-blue (96,91,139) from the blue-lit glass and the cruiser light bar; the render there is crowd heads and the dark building base (66,53,47).
- Tower grid 6x4 strict: **5/24** (R39 5/24, R38 7/24). Misses, delta render - ref (R,G,B): r0c0 (-8,+14,-15), r0c1 (-11,-5,-10), r0c3 (+19,+13,+5), r0c4 (-38,-30,-22), r0c5 (-5,+5,-11), r1c0 (+7,+15,+36), r1c1 (+3,+3,+12), r1c4 (-45,-39,-32), r1c5 (-3,+1,-16), r2c0 (-2,+1,+14), r2c1 (-23,-20,+1), r2c3 (-37,-26,-30), r2c4 (-40,-25,-26), r2c5 (-51,-27,-29), r3c0 (-55,-48,-57), r3c1 (-21,-19,-30), r3c2 (-49,-35,-30), r3c3 (-20,-13,-15), r3c5 (-58,-37,-33).
- White: DIXON sign-rect luma>200 **60** px (target 1300-1500: MISSED), clip>=254 0 (target 0: MET), max luma 203; frame non-sign >200 5904, frame clip>=254 0.
- Draw calls: low 307/514, medium 417/631, high 577/590, ultra 576/914 - all inside.
- Night check: r35_phone_030 lumaMean 0.222, max 230, black frac 0.046; ref_b still lumaMean 0.163. Context-loss guard: ctx before (lost 0) -> ctx lost (lost 1) -> ctx restored (lost 1, restored 1); after_ctxloss still black frac 0.000.

## Targets
- 640 ref_a 71.927 MISSED (R39 71.878, target 71.878); ref_b 50.024 MISSED (R39 48.689, target 45.910); ref_c 62.003 MISSED (R39 61.963, target 61.963); ref_d 70.073 MISSED (R39 69.954, target 69.954).
- 1280 ref_a 73.390 MET (R39 73.485, target 73.485); ref_b 49.899 MISSED (R39 49.823, target 46.568); ref_c 62.434 MISSED (R39 62.396, target 62.396); ref_d 72.008 MISSED (R39 71.866, target 71.866).
- Band 76.20 MISSED (target 52.79). Tower grid 5/24 MISSED (target 24/24). DIXON sign-rect 60 px MISSED (target 1300-1500).
- OCEAN sign (111,44,82) vs (201,98,130) MISSED. Hero car body (32,23,31) vs (71,36,39) MISSED. Car red-lamp patch (105,69,68) vs (168,108,99) MISSED. Plate rect (0,3,8) vs (167,136,130) MISSED. Road bottom-right (81,67,54) vs (27,20,18) MISSED. Road bottom-left (11,12,19) vs (51,28,29) MISSED. Blue-lit glass band rows 246-302 (57,46,39) vs (105,96,146) MISSED.

## Changes in R40
- `public/round32.js`: hero car CAR pose centre (198.65, 70.66), heading 0.471 rad (was 199.4975, 67.4259, 2.8569 rad; rear 0.9 m from the eye); tailLit is its own dim material (0.85, 0.20, 0.13), no longer the R18 HDR brake material; R32 hero ground light pool set to 0.0.
- `public/round39.js`: OCEAN VIEW dark backing board removed; sign texture background #d8578f with a white core; sign emissive 5.0; halo cap 0.12; tower emissive 1.5 via R35.setTune; lamp planes 0.72 x 0.15 m at local (+-0.52, 0.905, -2.388) plus centre lens (0, 0.905, -2.39); R18 palm at x 211.55, z 28-40 moved to z -13; R36 blue-glass wall state bld = 0 (tested on, reverted).
- `public/round35.js`: T34 palette wall [74,61,62], dark [64,54,56], strip [92,70,68], slabK 1.22, winK 0.58, litP 0.030, lit [120,90,66], band [140,110,88], grad 0.22, base [38,34,42]; window test fx 0.24-0.74, fy 0.34-0.72; sign white point 0.9985 (was 0.992).
- `public/round36.js`: facade paint retuned (upper floors grey-blue, blue band floors 5-6, dark navy below) - left off in ref_b.
- `public/game.js`: APP_VERSION 3.20.0. Windows zip 219,654,471 bytes, SHA-256 df095792ae70764a792d300dc51d11eb9d70bf870d36fc315b0cf8fe952c2566.
