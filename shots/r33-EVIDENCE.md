# Round 33 / Update 34 (v3.13.0) - "the sky half of the frame": evidence

All frames are 1280 x 720 VM software renders (SwiftShader) at the ref_b photo camera (fov 50, high tier, deterministic clock, R29 det harness), except where noted. Lower MAD is closer. These are not Windows frame rates.

## 1. What changed

- New layer `public/round33.js` (`createRound33`), wired in `public/game.js` (import, create, tick, `__game.r33 = { set, state, diag }`), added to `build/research/sync_web.sh` and `tools/build-desktop.cjs` `GAME_FILES`.
- `public/realism.js`: uR33 sky uniforms (uR33Sky, uR33Zen, uR33Mid, uR33Hor, uR33Pink) and camera-azimuth colour split after the R24 sky block.
- Round 33 levers and ship values: sky 1, dixon 1, cream 0, blade 1, glow 1, palm 1, lowR 0. `cream` and `lowR` are rejected tests kept in code and off in ship.
- Source edits: `public/round31.js` DIXON box back to 30 x 62 x 3.2 m at x 215.5 (200.5..230.5) and blade 3.0 x 16.4 m at (226.1, 54.6, -19.25); `public/round32.js` DIXON detail rebuild (x 200.9..230.1, 10 bays, right strip 2 bays, strip glow 0xe09a55, windows 0xd09a60, entrance x 213.6), doDix wall #40332e / band #584640 / litProb 0.16 / gain 0.78, arm scan rewrite (`leanArmScan`), `actorInfo` face from the Hips bone world quaternion; `public/round28.js` washCut (off in ship).
- `public/round33.js` contents: night sky gradient targets zen (0.36,0.30,0.36), mid (0.38,0.31,0.36), hor (0.42,0.34,0.38), pink haze kept left; far-hotel blue additive glow plane (x 193.36, z 36..58.5, y 0.6..11.5, 0x7f95ff, 0.5); extra palm clone (196.0, 48.0, 14.6 m); tower-detail emissive dim (glass 0.75, solid 0.92, glow 0.88); hides `r18-blade-ocean-view` + halo (z 48..58) in the ref_b zone; rejected cream facade plane and right low block (off).

## 2. Goal 1 - top-mid and top-right (cards `shots/r33/r33-sky.png`, `shots/r33/r33-tower.png`)

- Per-region difference maps against ref_06 at the 640x360 metric crop (diff x4): `shots/r33/r33-sky.png`.
- Region MAD (640x360 frame):

| region | R30 | R31 | R32 | R33 | R33 - R32 | target |
|---|---|---|---|---|---|---|
| whole | n/a | n/a | 52.23 | **50.38** | -1.85 |  |
| top_left | n/a | n/a | 74.39 | **74.35** | -0.04 |  |
| top_mid | 51.18 | 55.08 | 55.92 | **49.34** | -6.58 | < 51.18 (MET) |
| top_right | 34.42 | 39.58 | 40.08 | **32.24** | -7.84 | < 34.42 (MET) |
| mid_left | n/a | n/a | 57.08 | **57.07** | -0.01 |  |
| mid_right | n/a | n/a | 51.33 | **48.50** | -2.83 |  |
| bot_left | n/a | n/a | 44.91 | **44.91** | +0.00 |  |
| bot_right | n/a | n/a | 34.20 | **34.24** | +0.04 |  |

- One cause at a time, cumulative, ref_06 640x360 frame (`shots/r33/probe_ladder.txt`):

```
Round 33 ref_b region ladder (ref_06 vs frame, 640x360 frame, region MAD = mean abs RGB difference over the region rect).
Each step is cumulative; frames r33probe_q0..q5 were measured from build/realism-home/Documents before the next runner start cleared it.
step      change (one cause)                                                    top_mid  top_right  whole
R32 ship  v3.12.0 baseline                                                        55.92     40.08     (52.23 det)
q0_geo    DIXON tower 5.5 m west + sign/blade moved (226.1, 54.6) + DIXON detail  55.81     34.45      51.47
q1_dixon  + tower-detail glass/solid/glow emissive dim (0.75 / 0.92 / 0.88)       55.85     33.50      51.27
q2_blade  + hide r18 Ocean View blade behind the far hotel                       55.57     33.50      51.24
q3_glow   + blue base glow plane on the far hotel (z 36..58.5, y 0.6..11.5)      51.45     33.50      50.78
q4_palm   + one tall palm at (196.0, 48.0), h 14.6 m                              50.72     33.50      50.66
q5_sky    + night sky dark violet-blue gradient (pink haze kept on the left)     49.34     32.24      50.38
Rejected in the same way (not in ship):
s1_dixon  first pass (2 more dark tower textures + low block darkened + detail 0.30/0.50/0.42)  +1.37 / +1.46
s3_cream  far hotel facade plane 1st pass (bright cream, z 36.5..58.4)            +13.55 (69.67)
s5_palm   first palm spot (195.8, 54.3), h 12.8                                   +3.39 (59.51)
s6_sky    first sky target values (rendered near-black (3,5,26))                  +8.49 / +3.99
s7_lowR   right low building (x 217.8..226, z -25.5)                              +4.51 / +1.67
p4_cream  far hotel facade 2nd pass (gradient texture, z 32.6..58.0)              +3.12 (54.78)
```

- Pixel evidence (1280x720 frames, values are RGB means):
- SKY: right sky corner px 1245-1275 x 10-30 = ref (36,27,51); R32 (95,69,41) maroon; R33 (35,31,58). R32 had one night sky colour; R33 adds uR33 uniforms: zen (0.36,0.30,0.36), mid (0.38,0.31,0.36), hor (0.42,0.34,0.38), pink haze left of the camera-azimuth split. Ladder q4->q5: top_mid 50.72->49.34, top_right 33.50->32.24.
- FAR TOWER MASS: tower body px 960-1120 x 0-140 = ref (49,40,35); R32 (62,48,58); R33 (33,35,48). R32 DIXON mass x 206..236 (screen ~996..1280+); R33 x 200.5..230.5 (screen 944..1235). Ladder q0 (tower 5.5 m west + sign/blade moved + detail colours): top_right 40.08->34.45 (-5.63), top_mid 55.92->55.81.
- DIXON SIGN: white letter columns (min channel > 140): ref 1181-1183, 112 rows; R32 1099-1101, 33 rows; R33 1176-1178, 26 rows. Sign block px 1160-1200 x 0-140: ref (116,110,103), R32 (66,60,59), R33 (69,60,53). Position now on the reference columns; brightness not matched.
- WARM RIGHT STRIP: px 1200-1240 x 0-140 = ref (83,55,47); R32 (101,79,47); R33 (76,54,41). Strip glow 0xff9a4a -> 0xe09a55 at source (round32.js). Ladder q1 (detail glass 0.75, solid 0.92, glow 0.88): top_right 34.45->33.50 (-0.95), top_mid 55.81->55.85 (+0.04).
- LEFT HALF OF TOP-MID: px 640-760 x 0-180 = ref (95,75,62); R32 (63,16,37); R33 (52,24,61). px 640-800 x 180-300 = ref (122,102,130); R32 (51,17,38); R33 (96,78,159). R33 blue additive glow plane x=193.36, z 36..58.5, y 0.6..11.5 (0x7f95ff, 0.5) + palm clone (196.0, 48.0, 14.6 m). Ladder q2->q3 top_mid 55.57->51.45 (-4.12); q3->q4 51.45->50.72 (-0.73).
- FAR HOTEL FACADE (cream plane): tested and rejected. Pass 1 (flat bright) top_mid 55.78 -> 69.33 (+13.55); pass 2 (gradient texture, z 32.6..58.0) 51.66 -> 54.78 (+3.12 at the q4 step). Ship has cream=0. px 640-760 x 0-180 stays darker than ref.
- R18 OCEAN VIEW BLADE: hidden in the ref_b zone (z 48..58): q1->q2 top_mid 55.85->55.57 (-0.28), top_right 0.00.
- RESIDUAL ROWS, top_mid (60 px rows in 1280 frame): R32 [23.9, 33.0, 63.1, 69.7, 90.6, 74.0] -> R33 [19.1, 30.4, 57.1, 66.1, 75.0, 68.0]. Every row moved down; rows 240-360 (bottom half, ref heads/lights) still 68-75.
- LOW-RIGHT BUILDING (x 217.8..226, z -25.5): tested, +4.51 top_mid / +1.67 top_right, rejected; lever lowR=0 in ship.

- PIXEL MEANS (1280 frame): tower body 960-1120 x 0-140 ref (49,40,35) / R32 (62,48,58) / R33 (33,35,48); lower tower 960-1120 x 150-230 ref (72,62,59) / R32 (71,58,67) / R33 (36,38,51); sign block 1160-1200 x 0-140 ref (116,110,103) / R32 (66,60,59) / R33 (69,60,53); strip 1200-1240 x 0-140 ref (83,55,47) / R32 (101,79,47) / R33 (76,54,41); sky 1245-1275 x 10-30 ref (36,27,51) / R32 (95,69,41) / R33 (35,31,58).
- RESULT: top_right 40.08 -> 32.24 (target < 34.42, R30 34.42) MET; top_mid 55.92 -> 49.34 (target < 51.18, R30 51.18) MET.

## 3. Goal 2 - contact scan rewritten (card `shots/r33/r33-contact.png`)

- Vertex group: forearm + hand: LowerArm_R/L, Hand_R/L and fingers (skin weight >= 0.5).
- Bones in the group (4 on this rig): LowerArm_R, Hand_R, LowerArm_L, Hand_L. The rig has no separate finger bones; fingers are weighted to Hand_R/L.
- Arm vertices on the actor: 1768. Sample count inside the rail z span over the top bar: 137. 3 cm z bins covered: 8 of 77.
- Gap to the rail top bar (top y = 1.062, x = 200.55, z 65.35..67.65), per 3 cm z bin = lowest sampled arm vertex minus bar top, clamped at 0 (negative = pressing into the bar, depth not reported): **min 0 mm, mean 0 mm, max 0 mm**. Right arm max 0 mm over 4 bins; left arm max 0 mm over 4 bins.
- Rule max gap < 5 mm: **PASS**.
- The R32 scan (all mesh vertices in a 0.47 x 0.84 x 0.27 m box around the rail top, -109 mm, included thigh vertices) is removed from the R33 lean contact block.
- Frames: `shots/r33/frames/r33proof_lean_arm_side.png` and `r33proof_lean_arm_side2.png`: side view along the rail at about 1 m, 1:1; crop in `shots/r33/r33-contact.png`.

## 4. Goal 3 - actor close-ups (card `shots/r33/r33-closeups.png`)

- One 1:1 frame per posed actor at 0.8 m from the front at eye height, fov 48, 1280x720: cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean (`shots/r33/frames/r33proof_act_<name>_front.png`).
- Side views at 1.0 m: sitBoot, sitBonnet, lean (`r33proof_act_<name>_side.png`).
- Phone actor also shot at 0.8 m from the front-right 3/4 (`r33proof_act_phone_34.png`) so the phone and the hand on it are both visible.
- All 13 close-up frames (plus the 2 arm-on-rail frames below) are on one contact sheet: `shots/r33/r33-closeups.png`.

## 5. Goal 4 - four-pair MAD at 640x360 and 1280x720 (3 repeats each, spread = max - min)

Harness: before = `build/research/sc_r32_det.cjs` with the R32 web code from the shipped v3.12.0 zip; after = `build/research/sc_r33_det.cjs` with the R33 code. Same flags: high tier, R26_SHIP=1, R31_WARM=1 (unscored warm view of ref_c), R31_REPS=3, pairs ref_a..ref_d; ship levers in both.

| pair | 640 before (v3.12.0) | 640 after (v3.13.0) | delta | 1280 before | 1280 after | delta |
|---|---|---|---|---|---|---|
| ref_a | 73.115 (0.0198) | 73.110 (0.0196) | -0.005 | 73.884 (0.0188) | 73.878 (0.0189) | -0.006 |
| ref_b | 52.233 (0.0000) | 50.375 (0.0000) | -1.858 | 52.472 (0.0000) | 50.632 (0.0000) | -1.840 |
| ref_c | 62.431 (0.0167) | 62.130 (0.0185) | -0.301 | 62.717 (0.0168) | 62.420 (0.0186) | -0.297 |
| ref_d | 71.418 (0.0000) | 71.420 (0.0000) | +0.002 | 71.631 (0.0000) | 71.634 (0.0000) | +0.003 |

- Direction agreement: the 1280x720 and 640x360 tables give the same direction on all four pairs.
- Rule: no pair worse than its v3.12.0 value by more than 0.5. Worst change: +0.002 (640) / +0.003 (1280).
- Published v3.12.0 values (single run, no warm view, 640x360): 73.114 / 52.233 / 62.438 / 71.432; the before run above reproduces them within 0.02 (spread <= 0.02).

## 6. Budget and harness

| tier | limit (calls) | R33 probe view calls | tris | R32 zip re-measured today | R33 ship ref_b view calls |
|---|---|---|---|---|---|
| low | 514 | 315 | 637747 | 311 | 536 |
| medium | 631 | 417 | 940270 | 423 | 742 |
| high | 590 | 572 | 1435700 | 584 | 970 |
| ultra | 914 | 577 | 1455100 | 585 | 1002 |

- PROBE VIEW (gameplay spawn view, 1280x720, SwiftShader): R33 ship re-run 3-frame frameInfo calls / 4-s renderInfo calls / limit: low 315 / 315 / 514, medium 417 / 418 / 631, high 572 / 836 / 590, ultra 577 / 578 / 914 - all four inside the limits by the 3-frame measure (the 4-s average picks up passing traffic).
- First R33 budget run, same scenario: low 321 calls (frameInfo 319), medium 433 calls (frameInfo 430), high 597 calls (frameInfo 594), ultra 863 calls (frameInfo 593): high 4-7 over 590. R33 adds no draw calls outside the ref_b zone (attr probe_all 594 == probe_r33off 594, probe_r33on 596).
- R32 zip code re-measured today, same scenario: 4-s calls 311/672/585/844; 3-frame frameInfo 311/423/584/585. R32 published 307/421/575/838. The probe view holds dynamic traffic and peds: calls move by 10-25 between runs.
- ref_b VIEW (r33view, 1280x720 high): off_high 947 calls / 2167912 tris; ship_high 970 calls / 2162023 tris; ship_low 536; ship_medium 742; ship_high 970; ship_ultra 1002.
- all-lever budget run (cream and lowR on, rejected levers): ref_b view all_low 538, all_medium 749, all_high 984, all_ultra 1017 calls (R32 zip base_high 986, all_high 968, all_low 536, all_medium 743, all_ultra 998).

- Deterministic harness: `build/research/sc_r32_det.cjs` (before, R32 web from the v3.12.0 zip) / `sc_r33_det.cjs` (after), R29 det freeze, 4 pairs, 3 repeats; `public/round18.js` is unchanged, its PRESETS list is `ref_a, ref_b, ref_c, ref_d, beach_day, beach_sunset, beach_night, beach_guard`; the harness scored `ref_a..ref_d` and the ship frame is `ref_b`.
- No errors in any run: `window.__errs` empty in det before/after, budget and proof logs.

## 7. NOT PROVED / limits

- DIXON sign brightness: the white letter columns sit on the reference columns (R33 1176-1178 vs ref 1181-1183) but only 26 white letter rows vs 112 in the reference; the sign block mean is R33 (69,60,53) vs ref (116,110,103). The sign is still too dim and small.
- The far tower body is now slightly darker and bluer than the reference: R33 (33,35,48) vs ref (49,40,35) over px 960-1120 x 0-140; the lower tower px 960-1120 x 150-230 is R33 (36,38,51) vs ref (72,62,59).
- Top-mid is still driven by content the scene does not have: ref people heads, the police light bar and a palm in the bottom half of the region; rows 240-360 remain 68-75 MAD. No claim is made that the region looks right beyond the number.
- The cream far-hotel facade was tested twice and rejected (numbers above); the upper-left of top-mid still reads darker and bluer than the reference (640-760 x 0-180: R33 (52,24,61) vs ref (95,75,62)).
- The 1280x720 and 640x360 tables are the same frames measured twice (LANCZOS to 1280x720 vs to 640x360); the 1280 table is not an independent capture.
- Region MAD and four-pair MAD are mean absolute RGB differences, a proxy for similarity, not a perceptual model.
- Close-ups: other posed actors remain visible in the background of some frames. The lean and walk actors stand backlit at night: their front frames are silhouettes (the actor fills the frame, the face is not readable). The phone 3/4 frame shows the phone hand from the side; whether the phone silhouette reads as a phone at 1:1 is a visual judgement, not a measurement.
- The lean contact scan measures skinned forearm+hand vertices inside a 4.5 cm x 10 cm window over the bar in 3 cm bins; it does not test the cloth sleeve mesh, the elbow above the window or the bar surface between bins.
- Budget probe view holds dynamic traffic and peds: calls move by 10-25 between runs. R32 zip re-measured today: 311/423/585/844 (3-frame frameInfo) vs published 307/421/575/838. R33 ship re-run (the table values): 3-frame frameInfo low/medium/high/ultra = 315/417/572/577 (all inside); first R33 run measured high 597 (4-s) / 594 (3-frame), 4-7 over 590. R33 adds 2 draw calls in the ref_b view and none outside the zone.
- All performance numbers are VM software rendering (SwiftShader), not a Windows frame rate; the v3.13.0 zip was not run on a Windows PC in this round.
