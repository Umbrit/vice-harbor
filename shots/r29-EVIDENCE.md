# Round 29 / Update 30 (v3.9.0) - faces you believe, and a measure that does not lie

Build: v3.9.0, zip 219,562,917 bytes, SHA-256 `7ab6cd35e82ce4c866006fe1006a63cb45d9156b22754bed59e9388f569a48c5`.
All runs: VM with SwiftShader software rendering (high tier, 1280 x 720 captures, 640 x 360 MAD metric). No number here is a Windows frame rate.

## 1. Goal 1 - stable measure: three repeats of four pairs on one build

Harness: `__game.r29.det(true, seed 29)` in `public/game.js` + fixes in `round21.js`, `round20.js`, `round18.js`, `round9.js`, `round6.js`, `round7.js`, `round12.js`, `rural.js`, `realism.js`
(dt = 0 for all world ticks, time of day and wetness fixed, cloud / rain / cloud offset fixed, shader clocks from the fixed clock, TAA history reset and shadow map refreshed before every view, warm view ref_c, 2 accumulate frames).

| pair | run 1 | run 2 | run 3 | spread | limit |
|---|---|---|---|---|---|
| ref_a | 73.2278 | 73.2230 | 73.2230 | **0.0048** | <= 0.1 |
| ref_b | 52.3985 | 52.3985 | 52.3985 | **0.0000** | <= 0.1 |
| ref_c | 62.4115 | 62.4305 | 62.4688 | **0.0573** | <= 0.1 |
| ref_d | 68.7532 | 68.7532 | 68.7532 | **0.0000** | <= 0.1 |

- ref_b and ref_d are bit-identical over all 3 runs. ref_a run 2 and run 3 are bit-identical; run 1 differs in 363 pixels of 230,400 (0.16 %, all below 20/255). ref_c has a few glass-tower speckle pixels between runs.
- Round 28 same-session drift for comparison: +0.70 to +0.82 on ref_a, up to +4.71 on ref_d.
- Cross-process check: the same build measured in a second process (the lever run below, ship row) reads 73.104 / 52.361 / 62.423 / 68.879 -> difference -0.124 / -0.037 / +0.011 / +0.126 against the repeat run. Inside 0.1 on ref_b, ref_c; about 0.12 on ref_a and ref_d. So the "within 0.1" target holds inside one session (worst 0.057) and is missed by 0.03 across processes on ref_a and ref_d.
- Card: `shots/r29/mk_repeat.png`. Logs: `build/logs/r29_det7.out`, `build/logs/r29_mad.out`. Numbers: `shots/r29/numbers.json`.

### Four-pair MAD table, one change at a time (deterministic harness, high tier)

| variant | ref_a | ref_b | ref_c | ref_d | delta vs base |
|---|---|---|---|---|---|
| base: R28 ship look (faces off, face radius 8 m) | 73.121 | 52.362 | 62.405 | 68.879 | reference |
| + faces on (face radius 8 m) | 73.104 | 52.359 | 62.474 | 68.879 | -0.017 / -0.003 / +0.069 / 0.000 |
| + face radius 5 m = **ship** | 73.104 | 52.361 | 62.423 | 68.879 | -0.017 / -0.001 / +0.018 / 0.000 |

Nothing moves any pair by +0.5 or more, so nothing was reverted. The close face layer touches ref_a and ref_c by <= 0.07 MAD; the face radius 5 m cut removes most of the ref_c tangle (+0.069 -> +0.018). Card: `shots/r29/mk_mad.png`.

## 2. Goal 2 - high tier back inside the call budget

Calls = `frameInfo` (renderer.info.render.calls of the rendered frame) at the same probe view per tier, 1280 x 720. Budgets: low 514, medium 631, high 590, ultra 914.

| tier | R28 calls | R29 calls | budget | margin | verdict | R28 tris | R29 tris |
|---|---|---|---|---|---|---|---|
| low | 312 | **319** | 514 | +195 | inside | 553,740 | 538,884 |
| medium | 450 | **418** | 631 | +213 | inside | 1,008,768 | 898,096 |
| high | 618 | **579** | 590 | +11 | inside | 1,511,407 | 1,374,478 |
| ultra | 616 | **587** | 914 | +327 | inside | 1,494,095 | 1,505,509 |

- High tier: 618 -> 579 calls (-39). Changes: hotel stoop landing + 3 steps merged in ONE mesh (was 4 boxes), face + hair of a close actor merged in ONE mesh (was face mesh + hair cards mesh), close face + hair layer LOD radius 8 m -> 5 m (body hi layer stays at 8 m), shadow map refresh per view. The close-detail layer is kept.
- Attribution at the high attr view: all 577 calls; people off 523; people off + steps off 515; people on + steps off 547; people on + steps on 552.
- Clean default view: standard 552, clean 550 calls (R28: 612 / 608).
- Card: `shots/r29/mk_calls.png`. Log: `build/logs/r29_budget.out`.
- Limit: one probe view per tier; the high margin is 11 calls on that view, so a view with more close actors can add a few calls. `ri.calls` (multi-pass counter) reads 580 on high and 663 on medium; the table uses `frameInfo` as in Round 28.

## 3. Goal 3 - faces at 0.5 - 2 m

Face layer v2 (`public/life.js`, `attachFaceHi`, mesh `r28-face-hi`): ONE mesh per close actor (face + hair merged, one draw call), 4,904 tris with hair. On within 5 m (`FACE_R = 5`), 0 extra calls beyond.

- Skin: pore normal map (0.8 mm), tone mottling, vellus hair, roughness by surface, wrap subsurface scattering (warm `vec3(1.0, 0.42, 0.30)` bleed added in `lights_physical_pars_fragment`, skin and lips only - the first version also lit the wet eyes, they went pink in shade, fixed).
- Eyes: sclera, iris, limbic ring torus, pupil, catchlight, wet specular lobe (roughness 0.035), upper lid + lid fold + lower lid rim, 6 upper + 4 lower lashes.
- Ears (helix, concha, lobe, tragus), nose wings + nostrils, cheekbone, jaw line, cupid's-bow lips (hi face: closed mouth, no teeth).
- Hair: 38 cards (45 for long hair) - hairline row, baby-hair row, crown layer, back - with a strand atlas texture, root-to-tip gradient, specular (roughness 0.42). The side cards were removed after the first captures (they read as lumps in front of the ears); the lash, nose, ear and cheek sizes were reduced after the first captures.
- Teeth only when talking: hero idle jaw 0, talking 0 -> talking jaw 0.06, talking 1. Frames: `shots/r29/r29_hero_idle.png`, `shots/r29/r29_hero_talk.png`.

Three head builds, three stander models, 1:1 crops against GTA 6 reference head crops (`shots/r29/mk_faces.png`):

| build | model, angle, distance | luma ours / ref | luma ratio | sat ours / ref | sat ratio |
|---|---|---|---|---|---|
| 1 | casual-man, 3/4 right, 0.90 m | 52.5 / 152.8 | **0.34** | 0.209 / 0.219 | **0.95** |
| 2 | business-man, 3/4 left, 0.95 m | 136.3 / 57.2 | **2.38** | 0.295 / 0.130 | **2.28** |
| 3 | casual-woman, near profile, 0.95 m | 97.8 / 106.3 | **0.92** | 0.150 / 0.291 | **0.52** |

- Frames: `shots/r29/r29_head_b1_a.png`, `r29_head_b2_b.png`, `r29_head_b3_c.png` (+ 0.55 m frames `r29_head_b{1,2,3}_d.png`). Log: `build/logs/r29_faces.out` (errs []).
- **Not proved / limit:** the faces are NOT photo-level. At 0.9-1.0 m they read as a stylised cartoon mannequin with added parts: the ears, nose wings and cheekbone additions show as lumps, the hair is a kit cap plus cards, and the ratio table shows the tone is off by 2.4x on build 2 (over-bright) and 2-3x too dark or too grey on build 1 / build 3. The reference crops are different people in different light: ratios compare tone, not likeness. Pores, subsurface wrap and lashes exist in the shader and mesh but do not read at these distances in the VM frames.

## 4. Goal 4 - finger wrap

Per-object solver (`public/life.js`): `GRIP_WRAP` target arc per finger per prop, `GRIP_AXIS` per prop (wheel 68/27 mm, gun 70/31, phone 72/31, cup 60/45 from the hand origin, so the knuckle line clears the pad surface), `solveFingerCurls` scans the arc from the target down until a valid chain exists (tip on prop radius + 7.5 mm pad, PIP and DIP outside the pad circle, joint limits), `solveThumb` scans the thumb contact angle the same way. The metric now measures the gap in the finger curl plane to the grip cylinder (the old metric included the lateral finger offset and read 11 mm on a touching finger).

| prop (radius) | index | middle | ring | little | thumb | worst |
|---|---|---|---|---|---|---|
| steering wheel 19 mm | 0.00 mm, 140 deg | 0.00, 150 | 0.00, 140 | 0.00, 105 | 0.00, 74 | **0.00 mm** |
| pistol grip 17 mm | 0.00, 140 | 0.00, 150 | 0.00, 145 | 0.00, 105 | 0.00, 77 | **0.00 mm** |
| phone 13 mm | 0.00, 135 | 0.00, 145 | 0.00, 135 | 0.00, 105 | 0.00, 76 | **0.00 mm** |
| cup 36 mm | 0.00, 95 | 0.00, 105 | 0.00, 95 | 0.00, 80 | 0.00, 88 | **0.00 mm** |

- Round 28: index and little missed wheel / gun / phone by 6.3-11.6 mm; now all 20 finger rows (4 props x 5 fingers) read 0.00 mm. In-app log `build/logs/r29_holds.out` (errs []); cup re-captured in `build/logs/r29_cup.out` (first cup frames came out black; numbers identical).
- Card: `shots/r29/contact.png`. Frames: `shots/r29/r29_hold_*.png`, `r29_hand_*.png`.
- Limits: gap is solver geometry to the grip cylinder, not contact physics; held props are debug props on the right hand; left hand is not tested; the thumb arc (74-88 deg) is smaller than the fingers'.

## 5. Files

- Cards: `shots/r29/mk_repeat.png`, `mk_mad.png`, `mk_calls.png`, `mk_faces.png`, `contact.png`.
- Frames: `shots/r29/r29_head_*.png`, `r29_hero_*.png`, `r29_hold_*.png`, `r29_hand_*.png`.
- Numbers: `shots/r29/numbers.json`. Logs: `build/logs/r29_det7.out`, `r29_budget.out`, `r29_faces.out`, `r29_holds.out`, `r29_cup.out`, `r29_mad.out`, `r29_buildzip.out`.
