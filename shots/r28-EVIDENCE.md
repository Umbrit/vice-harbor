# Round 28 (Update 29, v3.8.0) - "real people up close": evidence

All numbers in this file are from VM runs (software rendering: SwiftShader, 1280x720 unless noted). They are not a Windows frame rate.
Cards: `shots/r28_face_strip.png`, `shots/r28_body_cmp.png`, `shots/r28_contact.png`, `shots/r28_cloth_steps.png`, `shots/r28_wash.png`, `shots/r28_mad_card.png`.
Raw frames: `shots/r28/` (r28_face_*m_{off,on}.png, r28_body_{off,on}.png, r28_hold_*.png, r28_hand_*.png, r28_cloth_sit.png, r28_cloth_lean.png, r28_stoop.png, r28_wash_{off,on}.png). MAD frames: `shots/r24/r24mad_r28*.png`.
Logs: `build/logs/r28_probe2.out`, `r28_holds.out`, `r28_budget2.out`, `r28_mad5.out`, `r28_mad_metrics.txt`, `r28_faces.out`.

## 1. Goal 1 - bodies

- Close body tris, per actor (`attachBodyHi` in `public/round19.js`, mesh `r28-body-hi`, skinned to the same bones):
  - base close body: casual-man **5,936** tris, casual-woman 5,616, business-man 5,936, business-woman 5,616 (unchanged from R19).
  - hi layer: about **4,500** tris per actor; one hand **1,120** tris (5 fingers + thumb with nails, both hands); total about **10,400** tris per close body within 8 m.
- Hi body parts: shoulder cap, elbow, wrist, knee + patella, ankle, neck tendons, collarbone, trapezius, shoulder blades, placket, buttons, belt, shoes with sole, heel and laces. Clothed chest uses the torso loft (no bump); a pectoral swell (3 mm) is added for shirtless actors only.
- Measured on screen (probe, 8 m range): **7 actors on, 51,504 hi tris** on screen (7.3k average, including actors partly off screen), max distance 7.44 m.
- Picture: `shots/r28_body_cmp.png` = close body OFF | ON 1:1 crop next to ref_b and ref_d person crops at the same height.
- Limit: the mesh is still faceted low-poly. It reads better at 2-8 m; at 1 m it does not match a photoreal render. The reference people are not an identity match.

## 2. Goal 1 - faces

- `attachFaceHi` (`public/life.js`, mesh `r28-face-hi` + child `r28-hair-cards`): eyelids, iris, brows, wider nose with nostrils, fuller lips, jaw line, ears, 13 hair cards (alpha-tested strand texture), pore shader (hiMat) and hair card material. About **2.8k** extra tris per close face.
- ON only within **8 m** (`HI_R = 8`), face + body together; 0 extra calls beyond 8 m.
- Before/after 1:1 crops at 1 m, 2 m, 4 m: `shots/r28_face_strip.png` (frames `r28_face_{1,2,4}m_{off,on}.png`).
- Limit: the face is still cartoon-style. Lips, nose, jaw and ears are clearly larger in the ON frames; the 4 m ON/OFF difference is small. It does not match the photoreal reference at 1-2 m.

## 3. Goal 1 - contact

### Fingers (solved analytic grip, `attachHandGrips` / `GRIP_CURLS`, props as children of Hand_R)

Model result: gap of the finger tip to the prop surface (mm) and wrap angle round the prop. Shots: `shots/r28_contact.png` (hold + hand close-up for each prop).

| prop | radius | middle finger | ring finger | index finger | little finger |
|---|---|---|---|---|---|
| steering wheel | 19 mm | 0.00 mm, 161 deg | 0.00 mm, 152 deg | 6.28 mm, 85 deg | 6.27 mm, 85 deg |
| pistol grip | 17 mm | 0.00 mm, 179 deg | 0.00 mm, 144 deg | 7.97 mm, 86 deg | 7.97 mm, 86 deg |
| phone | 13 mm | 0.00 mm, 139 deg | 0.00 mm, 170 deg | 11.58 mm, 86 deg | 7.96 mm, 29 deg |
| cup | 36 mm | 0.00 mm, 120 deg | 0.00 mm, 107 deg | 0.00 mm, 96 deg | -0.33 mm, 86 deg |

- The two middle fingers close all four props (tip gap 0.00-0.01 mm, wrap 120-179 deg). The index and little fingers close the cup but stay 6.3-11.6 mm off the wheel, gun and phone: in the A-pose hand their knuckles sit 12-16 mm off the thin prop surface. This is a real gap, not hidden.
- The steering wheel is a debug prop for the hold test (in-game car wheel unchanged). Hand pose targets are solved by a small arm IK (`ikArm` in `life.js`) for the drive and cup poses.

### Feet on steps

- Ocean Drive hotel stoop (`buildStoop` in `public/round28.js`, group `r28-hotel-stoop`): 4 steps in front of the Ocean View lobby (z = 62.0, width 2.4 m, x 193.42-195.25), landing **0.79 m**, steps **0.63 / 0.47 / 0.31 m** above the 0.15 m sidewalk. Round 15 `groundAt` and `updateGround` now use the step hook (`R15.setSteps`).
- Player walk (round 15 sim, `teleport(195.55, 62.0, -PI/2, 0)` + `sim(3.8, ['KeyW'])`): x 195.53 -> 193.80, ground 0 -> **0.79 m**, step-ups **4**, step-downs 1, mean foot height error **1.64 cm**, 23 samples. The hotel collider stops the player at x = 193.8 (on the landing).
- 4-step stair (R20 demo, x 203, z 46): 8 steps, step-ups **4**, mean slip **0.16 cm**, worst single-frame slip 6.98 cm, mean foot height error **0.57 cm**.

### Cloth contact (mm)

- Sit (`hemMaterial` v2: seated spread 45 mm + hem drop 36 mm, uniform in the shader): coat-back vertex nearest the seat plane (hips - 10 cm): **28.9 mm** above the plane before the drape; the 36 mm hem drop carries the coat through the plane. With the plane at 0.46 m the same drape gave **6.0 mm -> 1.2 mm** (probe run). The nearest-vertex number depends on where the seat plane cuts the hem: this is the weak number of the round.
- Lean: back-side coat push **1.6-27.3 mm** (shoulder to hem, 66 verts); a wall placed where the pushed coat ends: gap **27.2 mm -> 0.0 mm**, 1-2 verts in contact.
- Folds: 6 mm static ridges on coat / skirt (`OUTER_FOLD.amp`), 50 mm hem sway on walk (R12) + sit spread / drop + lean push (R28).

## 4. Goal 1 - the four-pair MAD table (one change at a time, high tier, acc 2, paused-free run)

MAD = mean absolute difference to the GTA 6 reference frames, 640x360 (`build/research/r24_metrics.py`). Lower is closer. Delta against the base row (v3.7.0 look with all R28 levers off). Raw frames: `shots/r24/r24mad_r28*_ref_*.png`.

| variant | ref_a | ref_b | ref_c | ref_d | delta (a / b / c / d) |
|---|---|---|---|---|---|
| base: v3.7.0 look (R28 levers off) | 73.03 | 53.18 | 62.96 | 69.00 | reference row |
| + people (close-detail layer <= 8 m) | 73.85 | 53.18 | 63.06 | 69.01 | +0.82 / 0.00 / +0.10 / +0.01 |
| + steps (hotel stoop) | 73.79 | 53.22 | 62.89 | 69.88 | +0.76 / +0.04 / -0.07 / +0.88 |
| + hotel wash, washK 0.6 (shipped) | 73.79 | **52.29** | 62.84 | 70.78 | +0.76 / **-0.89** / -0.12 / +1.78 |
| + hotel wash, washK 1.0 | 73.73 | 52.54 | 62.83 | 71.06 | +0.70 / -0.64 / -0.13 / +2.06 |
| combination: people + steps + wash (washK 1.0) | 73.81 | 52.49 | 62.47 | 73.71 | +0.78 / -0.69 / -0.49 / +4.71 |
| R27 ship row (v3.7.0, separate run) | 72.90 | 53.21 | 62.82 | 68.47 | -0.13 / +0.03 / -0.14 / -0.53 |

- Noise / drift: the harness is live (paused runs do not apply the R24 / R26 state, so all rows are unpaused, acc 2, as in R27). Rows that no lever touches drift with time: the stoop is off screen in the day pairs and the wash is night-only, yet both rows move on ref_a (+0.70 to +0.82 for every row after base) and ref_d (+0.88, +1.78, +2.06, +4.71 growing with elapsed time: clouds and traffic move). The v3.7.0 baseline measured again as base differs from the R27 ship row by +0.13 / -0.03 / +0.14 / +0.53.
- Read against that drift: people is neutral (ref_b 0.00, ref_d +0.01, ref_c +0.10); steps is neutral (ref_b +0.04, ref_c -0.07); the hotel wash is the only lever that moves ref_b (-0.89 at washK 0.6, -0.64 at washK 1.0), and ref_c moves -0.12 / -0.13.
- Revert rule: no change makes another pair worse by more than 0.5 beyond the drift on a pair it touches. Nothing was reverted. washK 1.0 was dropped for 0.6 because 0.6 gives the exact reference sky R/G and a better ref_b MAD.
- Cloth has no row: it changes only the hero coat, and the four reference views hide the player, so its row would equal base.

## 5. Goal 2 - ref_b band R/G (pink-lit hotel facade), fixed at source

Source fix: additive gradient plane `r28-hotel-wash` at x = 193.05 (z 44.2-79.8, y 5.65-15.6, colour 0xff3f9e), opacity = night * 0.40 * hotelWash * washK, visible only when night > 0.02. No global grade change. Shots: `shots/r28_wash.png` (`r28_wash_off.png`, `r28_wash_on.png` at 21.4 h, ref_b camera).

| ref_b band | R/G ref | R/G v3.7.0 | R/G washK 0.6 | R/G washK 1.0 | delta (0.6) |
|---|---|---|---|---|---|
| sky | 1.86 | 1.46 | **1.86** | 2.03 | **+0.00** |
| far buildings | 1.67 | 1.50 | 1.61 | 1.66 | -0.06 |
| mid buildings | 1.75 | 1.17 | 1.18 | 1.19 | -0.57 |
| street | 1.76 | 1.06 | 1.07 | 1.07 | -0.69 |
| pavement | 1.71 | 2.08 | 2.09 | 2.09 | +0.38 |

- The sky band R/G gap closes from **-0.40 to 0.00**; far buildings -0.17 -> -0.06; ref_b MAD 53.18 -> 52.29 (-0.89).
- The higher bands of ref_b (mid, street: -0.57, -0.69) are not touched: the wash covers the hotel facade only. Not proved: the rest of ref_b R/G.
- People and steps do not touch ref_b (53.18 / 53.22); the wash does not touch the day pairs.

## 6. Goal 3 - draw calls and tris per tier (same probe as R27, 1280x720, one frame, renderer.info reset)

| tier | calls v3.8.0 | calls v3.7.0 | budget | tris v3.8.0 | tris v3.7.0 | inside? |
|---|---|---|---|---|---|---|
| low | 312 | 311 | 514 | 553,740 | 519,437 | yes |
| medium | 450 | 415 | 631 | 1,008,768 | 955,985 | yes |
| high | **618** | 557 | 590 | 1,511,407 | 1,353,297 | **NO: +28 calls (4.7%)** |
| ultra | 616 | 571 | 914 | 1,494,095 | 1,434,645 | yes |

- LOD: the hi body + face layer is on only within 8 m of the camera (0 extra calls beyond 8 m). At the start view 8-9 actors are on (hi tris on screen 44k-66k).
- Clean standard 612 calls, clean clean 608 calls (R27: 539 / 533).
- High tier is 28 calls over budget at the start view. The close-detail layer adds about 3 calls per actor within 8 m (hi body, hi face, hair cards) plus shadow passes, plus the stoop (4 boxes). This was not reverted (Goal 1 needs it) and no tier gate was added. This is a miss on Goal 3 for the high tier only.

## 7. What is proved and what is not

Proved (numbers or pictures):
- close body tris 5,936 base + about 4,500 hi; hand 1,120 tris; 51,504 hi tris on screen for 7 actors within 8 m; body OFF/ON 1:1 crop next to reference people.
- face layer about 2.8k tris; OFF/ON 1:1 crops at 1, 2, 4 m.
- finger wrap: middle + ring fingers 0.00-0.01 mm / 120-179 deg on all four props; index + little fingers 0.0-0.3 mm on the cup and 6.3-11.6 mm on wheel, gun, phone (gap shown, not hidden).
- stoop: 4 walkable steps, player walk step-ups 4, ground 0 -> 0.79 m, foot height error 1.64 cm; 4-step stair step-ups 4, slip 0.16 cm, foot height error 0.57 cm.
- cloth: lean wall gap 27.2 -> 0.0 mm; sit nearest-vertex 28.9 mm before the drape at hips - 10 cm, 6.0 -> 1.2 mm at seat 0.46 m (weak: plane-dependent).
- ref_b sky band R/G 1.46 -> 1.86 (ref 1.86), far buildings 1.50 -> 1.61, ref_b MAD 53.18 -> 52.29; other pairs unchanged beyond drift.
- budget: low, medium, ultra inside; high 618 vs 590 (over).

Not proved / limits:
- Real Windows GPU frame rate. All numbers are from the VM (SwiftShader software rendering).
- Photoreal faces or bodies: still low-poly and cartoon-styled.
- Index and little finger wrap on wheel, gun, phone (6.3-11.6 mm gap).
- Seat contact at an arbitrary seat height (the hem drop is fixed at 36 mm).
- Stoop step-up beyond the Ocean View lobby (one stoop, one door).
- A host of MAD noise below about +-0.8 on day pairs: the drift is measured but not modelled.
- Paused captures cannot be used for MAD (they skip the R24 / R26 state); all rows are unpaused.
