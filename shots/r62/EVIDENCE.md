# Round 62 / Update 63 (v3.42.0) - evidence

- Version 3.42.0 (Update 63) on top of v3.41.0 (Update 62 / Round 61). Camera locked, unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`, det harness (`detWorld(29)` after the click), 1280 and 640 frames, 3 reps per pair. No 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no hidden content: R62 adds one real 2-tri mesh in the main scene (`r42-ocean-sign-quad` in `r42-ocean-sign`) and one real vertex-colour geometry mesh (`r62-mid-figure`, 9,224 tris). All unchanged regions equal the R61 frame exactly (delta 0.00: DIXON tower 32.84, DIXON sign 38.17, palm 51.40, DAD 41.17, hero car 39.98, plate 79.23, roads 24.87 / 19.05 / 14.46, near right 29.45): camera, renderer and post chain identical.
- Files: `public/round21.js` (`r53Over` stub `{on:false, removed:true}`), `public/round39.js` (`signTex()` step-4 canvas, `SIGN_GAIN`, `r42-ocean-sign` + `r42-ocean-sign-quad`, `buildMid()` rebuilt, R62C palette, tick sign colour), `public/game.js` (`APP_VERSION` 3.42.0), `public/download/index.html` (Update 63), `shots/r62/` (EVIDENCE.md, numbers.json, frames/ 24 det frames, crops/).

## Step 1 - OCEAN VIEW sign: post overlay removed, real depth-tested quad (SHIPPED)

- `r53-ocean-sign-over` (drawn after the post passes whenever the camera was in front of the wall within 60 m, overMat (0.95,0.88,0.87), painting over the officer) is removed; `r53Over()` returns `{on:false, removed:true, n:0}`.
- The sign is `r42-ocean-sign-quad` (2 tris, `MeshBasicMaterial`, canvas texture 1024x240, `toneMapped:false`, world space, parented to `r42-ocean-sign`), depth-tested with the rest of the scene.
- Raycast (locked camera, step 8, `build/logs/r62ray.out`):

| ray box | first hit | hits | pct | depth |
|---|---|---|---|---|
| old (160,232,400,295), 240 rays | `r42-ocean-sign-quad<r42-ocean-sign` | 188 | 78.3% | 8.0 m |
| old | `r62-mid-figure` (officer) | 50 | 20.8% | 3.2 m |
| old | `r18-metal-furniture` | 2 | 0.8% | 5.5 m |
| new (160,232,396,302), 270 rays | `r42-ocean-sign-quad<r42-ocean-sign` | 210 | 77.8% | 8.0 m |
| new | `r62-mid-figure` (officer) | 58 | 21.5% | 3.2 m |
| new | `r18-metal-furniture` | 2 | 0.7% | 5.5 m |

- Second hits old box: `r18-hotel-metal-trim` 153 / 63.8%, `r18-sign-ocean-view` 142 / 59.2% (the old texture plane behind the new quad), `r39-hotel-facade` 33 / 13.8%, `r23-relief` 1.3%.
- BEFORE (R60 evidence, same old box, 120 rays): `r18-sign-ocean-view` scene plane front-most 67.5% at 7.9 m, `r18-hotel-metal-trim` 30% first, `r39-hotel-facade` 24.2% second; the visible sign was the post overlay `r53-ocean-sign-over` (not a scene mesh: 0 raycast hits), drawn over the officer.
- **Is any part of the officer still painted over?** No. Every ray in the box that reaches the officer (20.8% old, 21.5% new) hits the officer first at 3.2 m, in front of the quad at 8.0 m; the quad is a scene mesh with depth test and the post overlay that painted over him is removed. The officer silhouette covers the "OCE" letters exactly where the reference officer stands. 1:1 crop with the officer in front: `shots/r62/crops/sign_officer_1to1.png` (2x `sign_officer_2x.png`).

### Step 1 numbers (1280 ref_b det frame `r62aft1280_ship_ref_b_r1.png`)

| box | R62 MAD | R61 MAD | delta | R62 mean (R,G,B) | ref mean (R,G,B) | R62 peak | ref peak |
|---|---|---|---|---|---|---|---|
| old 160,232,400,295 | 33.27 | 52.71 | -19.44 | 186.8, 97.1, 129.0 | 201.1, 97.6, 130.0 | 234, 220, 233 | 255, 249, 255 |
| new 160,232,396,302 | 34.31 | 51.66 | -17.35 | 185.1, 95.2, 127.2 | 199.2, 96.3, 127.9 | 235, 220, 233 | 255, 249, 255 |

- Gates: old box MAD 33.27 <= 52.71 OK (margin 19.44); new box 34.31 <= 51.66 OK (margin 17.35); old-box G 97.1 within 5 of 98 (-0.9), B 129.0 within 5 of 130 (-1.0); new box G 95.2 (-2.8), B 127.2 (-2.8).
- Letter area 205..396 x 236..294: (209.0, 100.7, 121.5) vs ref (217.2, 100.3, 121.3), MAD 29.12. Wall patch 200..380 x 234..252: (213.7, 59.5, 93.9) vs ref (215.1, 64.4, 93.5).
- **Peak note (honest):** the brief asks for the letter peak red to stay 252. It is 234 in the old box and 235 in the new box; R61 measured (252, 213, 225) because the visible sign was the post overlay drawn after the post chain (unoccluded, not tone-mapped). An unlit surface inside the main scene goes through OutputPass tone mapping + the r18/r9 grade + finish, whose ceiling at this camera is 235 red; 252 cannot be produced without a post-pass overlay, which is what Step 1 removes. G/B were kept: the old-box mean is (186.8, 97.1, 129.0) vs ref (201.1, 97.6, 130.0) (red 14.3 low: the missing peak levels plus the R61 letter fill being brighter than the ref).

## Step 2 - hotel mid: real content behind the mid box (SHIPPED)

- `r62-mid-figure` 9,224 tris (unlit vertex-colour geometry, world space): the officer at reference proportions at (197.30, 0, 69.47) - `frame(197.30, 0, 69.47, 0.55)`, narrower torso (chest rz 0.186, waist ~0.154), feet along the facing axis +/-0.21, sleeves z +/-0.19, lean shear on the officer vertices (x -0.023*y, z -0.126*y); the woman at the car (blobs tightened, hair top y ~2.07); lower storey 110 tris; hotel facade `r39-hotel-facade` 1,188 tris. R62C palette: polo [88,100,165], poloHi [107,116,166], poloSide [87,92,138], face [99,62,64], wskin [110,76,64], wskinDk [96,64,54], hair [78,58,62], hairHi [92,72,80], wskinHi [138,100,95], bikini [132,58,84], tattoo [92,64,58], badge [142,156,250], red [241,80,67].
- Raycast box 20..560 x 200..320 (step 27, 100 rays): first hits `r62-mid-figure` 35% at 2.9 m, `r39-hotel-facade` 26% at 8.5 m, `r19-close-ped` 17%, `r42-ocean-sign-quad` 18% at 7.9 m; second hits `r39-hotel-facade` 33%, `r62-mid-figure` 19%, `r18-hotel-metal-trim` 19%, `r18-sign-ocean-view` 13%.

| region / sub-box | R61 MAD | R62 MAD | delta |
|---|---|---|---|
| **hotel wall mid 20..560 x 200..320** | 55.37 | 41.91 | **-13.46** |
| left 20..160 x 200..320 | 59.67 | 38.95 | -20.71 |
| sign zone 160..400 x 200..320 | 51.44 | 39.58 | -11.86 |
| right 400..560 x 200..320 | 57.51 | 47.99 | -9.51 |
| top band 20..560 x 200..232 | 49.49 | 46.39 | -3.10 |
| bottom band 20..560 x 295..320 | 60.44 | 48.42 | -12.02 |
| hotel wall upper 20..560 x 20..200 | 56.63 | 56.56 | -0.06 |
| OCEAN VIEW sign 160..400 x 232..295 | 52.71 | 33.27 | -19.44 |

- Mid box mean R62 (138.6, 62.9, 91.7) vs ref (146.1, 64.8, 99.4); R61 (171.0, 65.9, 96.4). Target -2.00: met (-13.46). Crops: `shots/r62/crops/mid_ref_r62_r61.png` (ref | R62 | R61, 1:1), `shots/r62/crops/full_ref_r62_r61.png`.

## Step 3 - blue rows box 760..880 x 246..302: NOT shipped (reverted)

- Raycast (step 4, 420 rays): first hits are the R21 double-parked van body (`MeshStandardMaterial #dfe3e6`) 371 / 88.3% at 2.1 m and its glass (`#0e1a24`) 49 / 11.7%; behind it `Casual_Woman_5 Knit_Mustard` (`#7e533b`) 16.9% third hits and the R44 head (`#34323e`, emissive #1c2046 x0.6) 6.7%. No "blue" mesh draws the box.
- Attempt (probe v2, `build/r62/frames/r62v2.png`): van body+glass tinted blue with emissive moved the box mean to (36.5, 100.9, 228.8) but turned the van's whole unlit side bright blue: whole 38.90 -> 48.07, tower 32.84 -> 54.18, near right 29.45 -> 64.71, road bottom-right 14.46 -> 27.44, blue-glass 43.65 -> 45.22, blue rows 55.77 -> 62.19, band 48.70 -> 62.68, grid 12 -> 8. Reverted: no van material change ships; R61 cruiser emissive changes remain.
- Final: blue rows 55.74 (gate 55.77), box MAD 48.79 (R61 shipped 48.75 / R61 frame re-evaluated 48.84), box mean (94.6, 107.3, 157.0) vs ref (88.6, 102.0, 190.8): B target 190.8 (178.8..202.8) NOT met.

## Step 4 - letters narrowed toward ref stroke, tight glow (SHIPPED in the new quad texture)

- `signTex()` draws the 8 glyphs as polygons at the measured reference boxes (cap tops 236..268, baselines 270..295, 7-11 px strokes) with a tight 2-layer halo (halo1 blur 2.6, halo2 blur 6.0) instead of R61's 126 px Arial + shadowBlur 10; wall bands + dark slots from the reference; texture RGB pre-inverted through the post chain (face [255,98,122], halo1 [97,13,14], halo2 [160,10,12], shadow [81,41,46], wall bands), quad linear gain SIGN_GAIN [2.85, 2.6, 3.05].
- Result: new box MAD 51.66 -> 34.31, old box 52.71 -> 33.27, letter area (209.0, 100.7, 121.5) vs ref (217.2, 100.3, 121.3), G/B kept in both boxes, peak 234/235.

## Gates (1280 ref_b det frame)

| reading | R62 | gate | R61 | result |
|---|---|---|---|---|
| band (rows 240..360, cols 640..980) | 48.69 | <= 48.70 | 48.70 | OK |
| blue rows (rows 246..302, cols 640..980) | 55.74 | <= 55.77 | 55.77 | OK |
| tower region (rows 0..360, cols 950..1280) | 32.84 | <= 32.84 | 32.84 | OK |
| strict grid | 12/24 | >= 12 | 12/24 | OK |
| whole frame 1280 ref_b | 38.897 | - | 40.462 | better by 1.565 |
| blue box 760..880 x 246..302 MAD | 48.79 | <= 48.75 (Step 3 target) | 48.75 shipped / 48.84 re-eval | over (Step 3 not shipped) |
| blue box mean (R,G,B) | 94.6, 107.3, 157.0 | B within 12 of 190.8 | 94.6, 107.3, 156.9 | B target NOT met |

## Eight pairs (MAD vs reference; 3 reps each, reps identical to 0.000)

| res | pair | R53 | R60 | R61 | **R62** | delta vs R61 | within 0.20 of R61 | best prev | note |
|---|---|---|---|---|---|---|---|---|---|
| 640 | ref_a | 70.853 | 70.857 | 70.850 | **70.860** | +0.010 | OK | 70.850 | above best prev +0.010 (within gate) |
| 640 | ref_b | 40.072 | 39.542 | 39.536 | **37.928** | -1.608 | OK | 39.536 | at best |
| 640 | ref_c | 48.553 | 48.566 | 48.565 | **48.562** | -0.003 | OK | 48.553 | above best prev +0.009 (within gate) |
| 640 | ref_d | 60.845 | 60.847 | 60.832 | **60.848** | +0.016 | OK | 60.832 | above best prev +0.016 (within gate) |
| 1280 | ref_a | 72.455 | 72.460 | 72.454 | **72.454** | +0.000 | OK | 72.454 | at best |
| 1280 | ref_b | 40.989 | 40.468 | 40.462 | **38.897** | -1.565 | OK | 40.462 | at best |
| 1280 | ref_c | 49.209 | 49.203 | 49.213 | **49.207** | -0.006 | OK | 49.203 | above best prev +0.004 (within gate) |
| 1280 | ref_d | 62.722 | 62.725 | 62.730 | **62.724** | -0.006 | OK | 62.722 | above best prev +0.002 (within gate) |

- All eight within 0.20 of R61 (delta <= +0.20; better is OK). Worst delta vs R61 +0.016 (640 ref_d), best -1.608 (640 ref_b). 3 of 8 at or below the best value ever measured; 5 sit 0.002..0.016 above the best earlier-round value (deterministic sub-noise differences from the new mid figure and the quad).

## 17 named regions (1280 ref_b; R59 / R60 / R61 / R62)

| region | R59 | R60 | R61 | **R62** | delta vs R61 | best prev | flag |
|---|---|---|---|---|---|---|---|
| hotel wall upper | 57.15 | 56.63 | 56.63 | **56.56** | -0.07 | 56.63 | OK |
| hotel wall mid | 58.17 | 55.21 | 55.37 | **41.91** | -13.46 | 55.21 | OK |
| OCEAN VIEW sign | 60.05 | 52.76 | 52.71 | **33.27** | -19.44 | 52.71 | OK |
| centre building 480-640 | 35.29 | 35.30 | 35.29 | **35.34** | +0.05 | 35.29 | **ABOVE best prev by +0.05** |
| DAD building 600-700 | 41.17 | 41.17 | 41.17 | 41.17 | +0.00 | 41.17 | OK |
| palm 700-840 | 51.40 | 51.40 | 51.40 | 51.40 | +0.00 | 51.40 | OK |
| blue-glass 760-940 | 43.67 | 43.67 | 43.65 | 43.65 | +0.00 | 43.65 | OK |
| blue rows246-302 | 56.41 | 56.42 | 55.77 | **55.74** | -0.03 | 55.77 | OK |
| DIXON tower 950-1280 | 32.84 | 32.84 | 32.84 | 32.84 | +0.00 | 32.84 | OK |
| DIXON sign 1157-1205 | 38.17 | 38.17 | 38.17 | 38.17 | +0.00 | 38.17 | OK |
| hero car 230-560 | 39.99 | 39.98 | 39.98 | 39.98 | +0.00 | 39.98 | OK |
| car red lamp 400-560,370-430 | 84.22 | 84.20 | 84.20 | 84.16 | -0.04 | 84.20 | OK |
| plate 276-331,527-569 | 79.23 | 79.23 | 79.23 | 79.23 | +0.00 | 79.23 | OK |
| road bottom-left | 24.87 | 24.87 | 24.87 | 24.87 | +0.00 | 24.87 | OK |
| road bottom-mid | 19.05 | 19.05 | 19.05 | 19.05 | +0.00 | 19.05 | OK |
| road bottom-right | 14.46 | 14.46 | 14.46 | 14.46 | +0.00 | 14.46 | OK |
| near right 960-1280,360-720 | 29.45 | 29.45 | 29.45 | 29.45 | +0.00 | 29.45 | OK |

- Per-channel means of every region (build vs ref) are in `shots/r62/numbers.json` (`regions_table`).

## Tier census (high tier, fixed-step, 3 fresh runs)

- Probe `build/research/sc_r60_census2.cjs` (unchanged from R61), high tier, 20 fixed steps dt 0.05 (simTime 1.0), frozen.

| run | meshes | instances | sprites | calls | tris | groups | frozen frame calls | frameInfo calls |
|---|---|---|---|---|---|---|---|---|
| r62cen2.out | 271 | 36 | 0 | 271 | 613958 | 144 | 343 | 342 |
| r62cen5.out | 271 | 36 | 0 | 271 | 613958 | 144 | 343 | 342 |
| r62cen10.out | 271 | 36 | 0 | 271 | 613958 | 144 | 343 | 342 |

- Identical in the three runs: **True** `{"calls": 271, "groups": 144, "instances": 36, "meshes": 271, "sprites": 0, "tris": 613958}`. Frame calls [343, 343, 343] <= 530: **True**; frameInfo calls [342, 342, 342]. R61: 269 meshes / 269 calls / 604,624 tris / 142 groups / frame calls 341.
- R62 vs R61 (same crowd state): +2 meshes (+`r42-ocean-sign-quad` in `r42-ocean-sign`, +`r62-mid-figure`), +9,334 tris = `r62-mid-figure` 9,224 + lower storey 110 (the 2-tri quad replaces the R61 2-tri sign backing plane); facade 1,188 unchanged; frame calls +2, frameInfo calls +2.
- Pool of 10 fresh runs on the final code: the crowd actor set at the pin varies between processes: 270 meshes / 600,142 tris x2 (r62cen1, r62cen3), 271 / 613,958 x4 (r62cen2, r62cen5, r62cen9, r62cen10), 274 / 630,944 x3 (r62cen4, r62cen7, r62cen8; frame calls 349, fi 348), 275 / 637,428 x1 (r62cen6). Reported: the lowest-tris state seen at least three times (271 meshes). No game code differs between runs. Full pool in numbers.json (`tier.pool`).
- **Mesh owning the 8 extra tris of R61 (604,624 vs R60 604,616):** `r39-hotel-facade`, the north-end return wall box of `buildHotel()` (world x FX-0.02..FX+0.55, z 60.8..63.3): R60 split it at y = 2.20 m into a lower-storey box (y 0.05..2.20, colours [112,56,72]/[84,40,54]) and an upper box (y 2.20..6.40, [88,36,54]/[58,24,36]). `GB.box()` adds 4 quads = 8 tris (no bottom), so one 8-tri box became two 8-tri boxes: +8 tris at the same 269 meshes, +8 frameInfoTris (684,437.33 -> 684,445.33). Source `public/round39.js` `buildHotel()` lines 64-65; top-24 census lists of r60cen3.out and r61cenB1.out are identical, isolating the change to this mesh.

## Delivery

- Windows zip rebuilt at normal compression (`zip -r -q`, level 6, not `-1`): `build/out/ViceHarbor-Windows-x64.zip` **223,181,083 bytes (212.8 MiB, 223.2 MB)**, sha256 `eeb283d3974a0579cfde870743c688c7b7a8bf45dd014a49c8c7b55a3a87c44d`. Target <= 225 MB: OK. R61 zip 237,046,667 bytes -> 13,865,584 bytes smaller. 213 files (186 under `resources/app/web`, 112 asset files); the zip holds `round39.js` with `r42-ocean-sign-quad`, `game.js` 3.42.0, `round21.js` with `r53Over` removed.
- Served: https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip -> http 200, 223,181,083 bytes, sha256 `eeb283d3974a0579cfde870743c688c7b7a8bf45dd014a49c8c7b55a3a87c44d`, **equals local: yes**.
- Download page: https://vice-harbor-75dm0r.freebuff.site/download/ -> http 200; shows `223,181,083 bytes (212.8 MiB)` (meta, summary, highlights), `Update 63 · v3.42.0`, `The zip file is 223 MB`, `Update 63 highlights`, `Update 62 highlights (previous)` kept.
- Upload relay removed after upload (worker.prod.js restored; POST /__upload/init -> 404); site published (production deploy 2026-12-25T19:52:58Z).

## Unmatched / not shipped (plainly)

1. **Peak red 252**: not reached (234 old box / 235 new box). The visible sign is now an unlit main-scene quad; the post chain caps red at 235 here. 252 needs the removed post overlay.
2. **Step 3 (blue box 760..880 x 246..302)**: not shipped. The box is the double-parked van (#dfe3e6 body 88.3%, glass 11.7%), not a blue mesh; tinting it blue wrecked tower / near-right / road-bottom-right / blue-glass / band (numbers above). B stays 157.0 vs ref 190.8; box MAD 48.79 (target 48.75 not claimed).
3. **Region centre building 480-640**: 35.34 vs best ever 35.29 (+0.05), the only region above its best-ever value; the woman's head/hair (new Step 2 content, x 520..560, rows 160..200) sits in this box and renders brighter than the dark reference there (R62 (96,40,48) vs ref (36,25,43)). The hotel wall upper box that also covers her improved (56.63 -> 56.56).
4. **Pairs vs best ever**: 640 ref_a +0.010, 640 ref_c +0.009 (vs R53), 640 ref_d +0.016, 1280 ref_c +0.004 (vs R60), 1280 ref_d +0.002 (vs R53) above the best earlier-round value; all eight are within 0.20 of R61 as required.
