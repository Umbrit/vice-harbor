# Round 53 / Update 54 (v3.33.0) - evidence

Final code: `public/game.js` static-NPC rig merge (`R53_AUTO` on, timers 2.5-60 s; player avatar and r35-root not merged); `public/round39.js` OCEAN overlay twin + `overK [0.7705, 0.7547, 0.8631]`; `public/round21.js` post wrapper draws the twin after all post passes; `public/round35.js` = R52 (tower probe reverted, grep R53REV = 0); `public/round26.js` = R52 (blue probe not shipped); `round39.js` `fl = 0.84` and the R52 rig-part LOD fix are unchanged. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no body or light hidden.

## Shipped / probed and reverted / left

- **Shipped:** Step 1 static NPC rig merge (high tier <= 560 in three fresh runs: 540 / 517 / 519); Step 2 OCEAN sign own unlit tone path (before (213, 108, 141) MAD 62.38 -> after (201, 98, 130) MAD 60.05, whole-frame MAD 41.0924 -> 40.9892).
- **Probed and reverted:** Step 4 tower recessed bay geometry (r2c0 fixed but strict grid 11/24 -> 4/24, tower region 33.63 -> 38.76).
- **Probed and left:** Step 3 blue-glass source material (box mean reached 61,60,83 but box MAD rose 33.26 -> 36.87; not shipped).

## 1. Step 1 - static NPC rig merge (shipped)

The gameplay-camera census (R52) showed full GLB crowd rigs at 38-358 m with no LOD. Found in shot at [8.35, 2.58, 17.98]: 8 static rigs, tags `ped` (city crowd), `r8` (Brennan) and `other` (CW [0,0,0], CM [-46,-47], [-48,-46]); `r35-root` (ref_b foreground) and `player` are excluded. `mergeRoot()` (`public/game.js`, extended in this round: sameMw/sameBind parents, frac() tiled UVs, trisReal, per-part parent removal) merges each rig to **one SkinnedMesh**: one geometry, one atlas (UV remap), skinIndex/skinWeight in bind space, same skeleton and bind matrix.

Det-frozen proof (`build/research/sc_r53_npc4.cjs` -> `build/logs/r53npc4.out`; frames `shots/r53/probes/r53x_before.png` / `r53x_after.png`; analysis `r53_npc3_an.py` -> `shots/r53/npc_merge.json`; crops `shots/r53/crops/r53_rig00..07_id*.png`): frame calls **360 -> 326** (-34), triangles 743555 -> 743555 (identical); whole-frame MAD 0.0033; outside the rig boxes 459 px changed, MAD 0.00313.

| rig | tag | pos | dist m | prims before | tris src | tris merged | atlas | sk | bind | crop MAD | crop max | changed px / crop px |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | other | [0, 0, 0] | 37.6 | 10 | 15020 | 15020 | 1024 px | True | True | 0.0000 | 0 | 0 / 7480 |
| 1 | ped | [-7.5, 0, -22.7] | 43.5 | 9 | 15004 | 15004 | 1024 px | True | True | 0.0000 | 0 | 0 / 2162 |
| 2 | ped | [-7.5, 0, -25.1] | 45.9 | 8 | 13372 | 13372 | 1024 px | True | True | 0.0000 | 0 | 0 / 2025 |
| 3 | ped | [32.5, 0, -24.4] | 48.3 | 9 | 13816 | 13816 | 1024 px | True | True | 0.0000 | 0 | 0 / 2300 |
| 4 | ped | [47.5, 0, -21.3] | 55.8 | 8 | 13372 | 13372 | 1024 px | True | True | 0.0007 | 1 | 6 / 3024 |
| 5 | r8 | [50.6, 0, -21.5] | 57.9 | 10 | 13648 | 13648 | 1024 px | True | True | 0.1496 | 31 | 62 / 1410 |
| 6 | other | [-46, 0, -47] | 84.8 | 9 | 13816 | 13816 | 1024 px | True | True | 0.0000 | 0 | 0 / 1512 |
| 7 | other | [-48, 0, -46] | 85.2 | 9 | 13816 | 13816 | 1024 px | True | True | 0.0000 | 0 | 0 / 1584 |

All 8 rigs: merged tris == summed source tris, 0 split, in-shot meshes per rig 8-10 -> 1; crop MAD 0.0000-0.0007 for 7 rigs, one rig (r8 Business_Man at 50.6,-21.5, rig 5) crop MAD 0.1496 (max 31 on 62/1410 px, <= 0.5); no rig merge bought zero calls, none reverted.

Three fresh tier runs (`build/logs/r53tiers1..3.out`):

| run | low | medium | high | ultra |
|---|---|---|---|---|
| r53tiers1.out | 277 | 380 | 540 | 540 |
| r53tiers2.out | 278 | 371 | 517 | 519 |
| r53tiers3.out | 272 | 366 | 519 | 519 |

Target high <= 560: **540 / 517 / 519** (R52 555 / 545 / 572). Traffic bodies and ped-lod groups were not touched (calls already under 560).

## 2. Step 2 - OCEAN sign own unlit tone path (shipped)

- **What:** `public/round39.js` hides the main `r42-ocean-sign` mesh (no bloom feed) and builds an overlay twin (`r53-ocean-sign-over`, MeshBasicMaterial with the same 1024x240 map, `toneMapped:false`, `fog:false`, DoubleSide) in the sign group so it shares the sign transform. `public/round21.js` post wrapper draws the twin after `origRender` + finally: `renderer.autoClear=false; setRenderTarget(null); depthTest=false; depthWrite=false; frustumCulled=false; renderer.render(ud.scene, camera)` — outside the global tone map, S-curve, saturation, shoulder, vignette and bloom. Gate: exterior scene only, camera within 60 m in front of the facade (`c.x < pos.x + 0.5 || dist > 60` -> no draw). The renderer counters are not reset (the overlay reports only its own delta; `frameInfo` stays intact).
- **Colour:** overlay colour = (0.95, 0.88, 0.87) x k, `overK = [0.7705, 0.7547, 0.8631]` in `round39.js` state (linear overlay RGB 0.732, 0.664, 0.751). k solved from the k=[1,1,1] frame: dec(target)/dec(measured) per channel.

| stage | frame | sign box mean (160,232,400,295) | sign MAD vs ref | whole-frame MAD (probe) |
|---|---|---|---|---|
| R52 base | r53b_pre.png | (213, 108, 141) | 62.38 | 41.0924 |
| r53s_0 | r53s_0.png | (226, 112, 139) | 60.57 | 41.6918 |
| r53s_1 | r53s_1.png | (201, 98, 130) | 60.05 | 41.6008 |

Probe frames were taken with the tower probe build in the background (whole-frame column is not comparable to R52); the sign box itself is independent of the tower. Solved stage r53s_1: mean (201, 98, 130) vs target (201, 98, 130), MAD 60.05 (R52 62.38). Frames kept: `shots/r53/probes/r53s_0.png`, `r53s_1.png`.

- **Final-code proof (det frames `shots/r52/frames/r52aft1280_ship_ref_b_r1.png` vs `shots/r53/frames/r53aft1280_ship_ref_b_r1.png`, `build/research/r53_sign_det_an.py` -> `shots/r53/sign_det.json`):**
  - sign region mean: before (213, 108, 141) -> after **(201, 98, 130)** (ref (201, 98, 130)); sign MAD before 62.38 -> after **60.05**.
  - whole-frame MAD: before 41.0924 -> after 40.9892 (-0.1032).
  - pixels changed vs R52 (> 3 levels): 70262 total, 48678 inside the sign quad (screen footprint [0, 183, 421, 338]: the repainted fascia), **21584 outside** the quad, outside mean abs 0.2132 (baseline R51->R52: 30417 px, 0.2826).
  - near-white outside the quad: 10481 px, mean abs shift 0.2521, max 59, **305 px > 3 levels** (R51->R52 baseline: mean 0.2469, 304 px > 3); near-red outside the quad: 103007 px, mean abs shift 0.4485, max 84, **5377 px > 3 levels** (baseline: mean 0.4022, 4759 px > 3). The outside-quad pixels are thin actor/edge AA differences of the same scale as R51->R52.
  - named near-white / near-red regions, mean shift R52 -> R53 (levels): DIXON sign 1150-1206,0-136 [0.0, 0.0, 0.0]; hero car 230-560,360-600 [-0.01, -0.01, -0.01]; hotel wall upper 20-560,20-200 [0.04, 0.08, 0.06]; centre building 480-640,0-200 [-0.02, -0.01, -0.0]; DAD 600-700,20-130 [-0.03, -0.02, 0.01]; DIXON tower 950-1280,0-360 [0.0, -0.0, -0.0]; road bottom-left 0-500,620-720 [0.0, 0.0, 0.0]; near right 960-1280,360-720 [0.0, -0.0, 0.0]; plate 276-331,527-569 [0.0, 0.0, 0.0]; car red lamp 400-560,370-430 [-0.05, -0.03, -0.02] — no region mean shifted by more than 0.1 level.

## 3. Step 3 - blue-glass at the source material (probed, not shipped)

Box 870,130,915,180, ref mean (61.39, 60.26, 83.07). After a ref_b pre-view (dusk state) the 4 `r18-condo` meshes carry `r26-condo-teal`:

| material | colour | linear | map | roughness | metalness | envMapIntensity |
|---|---|---|---|---|---|---|
| r26-condo-teal (glass, map 256x256) | #9b93be | [0.329, 0.29, 0.514] | 256x256 | 0.25 | 0.4 | 1.2 |
| r26-condo-teal | #eceff0 | - | - | 0.8 | 0 | 0.45 |
| r26-condo-teal | #9fd0d8 | - | - | 0.8 | 0 | 0.45 |
| r26-condo-teal | #d7e3e8 | - | - | 0.8 | 0 | 0.45 |

Lights (active at that state): Hemisphere 0.74 #bed6fc; sun Directional 2.74 #fff4e0; second Directional 0.39 #9db8ff; Point 6 #2ee6a6; r39-tail 0.3; r35-fill 0.14; r35-phone 0.18; r43-kerb-spot 12.5; environment PMREM sky map 1536x2048. What the sky/sun adds to the box: base (37, 47, 71) minus envMapIntensity 0 (24, 28, 38) = **12.6/18.7/32.9**.

| stage | change (all 4 teal mats, as R52 lever did) | box mean | box MAD | full blue-glass region MAD |
|---|---|---|---|---|
| r53b_pre | base R52 (colour x 1.55, 0.62, 0.88) | (37, 47, 71) | 33.26 | 43.18 |
| r53b_env0 | envMapIntensity 1.2 -> 0 | (24, 28, 38) | 46.09 | 42.98 |
| r53b_col1 | colour x k1 | (59, 59, 81) | 35.33 | 45.27 |
| r53b_col2 | colour = lin [1.8071, 0.6851, 0.9725] | (62, 60, 84) | 37.16 | 45.82 |
| r53b_col3 | colour = lin [1.7558, 0.6821, 0.9579] | (61, 60, 83) | 36.87 | 45.74 |
| r53b_rgh | col3 + roughness +0.25 | (60, 60, 85) | 37.01 | 45.65 |

The colour lands the box mean at (61.20, 60.10, 83.21), but box MAD rises 33.26 -> 36.87 and the full blue-glass region MAD rises 43.85 -> 45.74 (roughness +0.25: MAD 37.01): **not shipped**, `public/round26.js` stays at R52. Old (67,60,68) line (760,0,940,240) remains covered and not measurable. Probe frames `shots/r53/probes/r53b_pre/env0/col1/col2/col3/rgh.png`; numbers `shots/r53/blue_probe.json`.

## 4. Step 4 - tower bay and crown cells, recessed geometry (probed and reverted)

Tinting stopped. `public/round35.js` got real window depth on `r43-tower-face`: glass recess 0.30 -> 0.62 m, window boxes recessed, reveal jambs and head soffit boxes (stone mesh 12k -> 29,236 tris), no bay tint. Probe frame `shots/r53/probes/r53t_face.png`; numbers `shots/r53/tower_probe.json`.

| cell | box | R52 ren | R52 chDiff | R53 ren | R53 chDiff |
|---|---|---|---|---|---|
| r0c0 | [950, 5, 1000, 65] | (23, 28, 27) | [-13.2, -2.6, -13.8] | (40, 42, 31) | [4.2, 11.9, -9.9] |
| r0c1 | [1000, 5, 1050, 65] | (37, 32, 35) | [-13.6, -11.9, -7.1] | (62, 51, 45) | [11.8, 7.4, 2.9] |
| r0c2 | [1050, 5, 1100, 65] | (40, 35, 38) | [-2.5, 1.8, 7.7] | (71, 57, 48) | [28.0, 24.1, 17.4] |
| r0c3 | [1100, 5, 1150, 65] | (47, 40, 40) | [5.6, 5.0, 7.2] | (83, 65, 53) | [41.5, 29.2, 20.7] |
| r0c4 | [1150, 5, 1200, 65] | (100, 96, 94) | [2.1, 4.4, 7.9] | (106, 100, 95) | [7.7, 8.5, 9.6] |
| r0c5 | [1200, 5, 1250, 65] | (74, 49, 46) | [-1.6, 0.4, 2.0] | (80, 60, 49) | [4.3, 11.7, 4.8] |
| r1c0 | [950, 65, 1000, 125] | (33, 32, 34) | [-13.8, -8.1, 4.4] | (55, 50, 40) | [8.7, 9.6, 10.7] |
| r1c1 | [1000, 65, 1050, 125] | (57, 54, 40) | [7.2, 12.6, 13.8] | (80, 71, 48) | [30.9, 30.1, 21.4] |
| r1c2 | [1050, 65, 1100, 125] | (53, 52, 39) | [6.2, 14.6, 6.3] | (84, 74, 49) | [37.3, 36.3, 16.6] |
| r1c3 | [1100, 65, 1150, 125] | (51, 46, 41) | [-1.5, 1.2, 0.4] | (84, 69, 53) | [31.7, 23.9, 12.5] |
| r1c4 | [1150, 65, 1200, 125] | (113, 109, 106) | [-7.6, -5.4, -2.0] | (117, 112, 107) | [-3.8, -2.4, -0.6] |
| r1c5 | [1200, 65, 1250, 125] | (84, 56, 50) | [1.7, -0.3, 1.4] | (89, 66, 52) | [6.6, 9.2, 3.3] |
| r2c0 | [950, 125, 1000, 185] | (41, 37, 34) | [-24.7, -20.8, -11.5] | (66, 56, 47) | [0.7, -1.5, 2.0] |
| r2c1 | [1000, 125, 1050, 185] | (81, 71, 50) | [3.3, 5.7, 10.9] | (103, 87, 62) | [25.4, 21.4, 23.4] |
| r2c2 | [1050, 125, 1100, 185] | (51, 43, 35) | [-10.4, -7.5, -6.0] | (81, 63, 48) | [19.3, 12.5, 7.8] |
| r2c3 | [1100, 125, 1150, 185] | (51, 44, 40) | [0.2, 1.3, -6.5] | (84, 66, 55) | [32.9, 23.5, 8.6] |
| r2c4 | [1150, 125, 1200, 185] | (53, 41, 42) | [5.8, 5.2, 5.1] | (87, 69, 56) | [39.6, 32.8, 19.6] |
| r2c5 | [1200, 125, 1250, 185] | (80, 51, 44) | [-1.5, 0.3, 0.5] | (86, 63, 50) | [4.9, 11.7, 5.6] |

Rows 0-2: 10/18 -> 4/18 (R52 cells within 10: r0c2, r0c3, r0c4, r0c5, r1c3, r1c4, r1c5, r2c3, r2c4, r2c5). r2c0 was fixed (+0.7, -1.5, +2.0) and r0c0 closer, but most bay cells over-brightened; strict 24: 11/24 -> 4/24; tower region 33.63 -> 38.76 (gate <= 33.60); band 50.55, blue rows 57.49. Reverted: `public/round35.js` restored from `build/research/round35.r52.js` (grep R53REV = 0), synced; final frames are clean R52 tower.

Row 3 (covered, listed separately): r3c0 ren (85, 71, 70) chDiff [-7.1, -6.8, -22.3]; r3c1 ren (53, 45, 44) chDiff [-19.0, -19.8, -25.6]; r3c2 ren (21, 24, 32) chDiff [-58.9, -40.8, -27.6]; r3c3 ren (47, 40, 43) chDiff [-6.6, -5.4, -2.7]; r3c4 ren (62, 47, 50) chDiff [19.5, 16.9, 20.2]; r3c5 ren (46, 35, 34) chDiff [-53.4, -33.5, -24.2] (R52; unchanged in final frames; foreground actor bodies).

## 5. Final numbers (24 frames new from the final code, 3 reps)

| res | ref_a | ref_b | ref_c | ref_d | R52 ref_a | R52 ref_b | R52 ref_c | R52 ref_d |
|---|---|---|---|---|---|---|---|---|
| 640 | 70.853 | 40.072 | 48.553 | 60.845 | 70.865 | 40.149 | 48.565 | 60.852 |
| 1280 | 72.455 | 40.989 | 49.209 | 62.722 | 72.453 | 41.092 | 49.206 | 62.725 |

Spreads: 640 ref_a 0.0000; 640 ref_b 0.0000; 640 ref_c 0.0000; 640 ref_d 0.0000; 1280 ref_a 0.0000; 1280 ref_b 0.0000; 1280 ref_c 0.0000; 1280 ref_d 0.0000. No pair worse than R52 by more than 0.02: YES (ref_b is 0.077 / 0.103 better on 640 / 1280 from the sign fix).

- Band 640-980,240-360: **50.56** (R52 50.57; Step 4 gate 50.48 not met: the tower probe that carried that gate was reverted; no regression vs R52). Rows 240-270 / 270-300 / 300-330 / 330-360: 59.7 / 57.1 / 44.2 / 41.2.
- Blue rows 246-302: **57.50** (R52 57.50; R52 line 57.50, Step 4 gate 57.40 not applicable after the revert, unchanged).
- Tower region 950-1280,0-360: **33.60** (R52 33.60; gate 33.60 met; tower code reverted to R52).

| region | ref | R52 | R53 | MAD R52 | MAD R53 |
|---|---|---|---|---|---|
| hotel wall upper | (131, 50, 70) | (123, 52, 64) | (123, 52, 64) | 57.1 | 57.1 |
| hotel wall mid | (146, 65, 99) | (169, 60, 90) | (163, 64, 91) | 59.9 | 58.3 |
| OCEAN VIEW sign | (201, 98, 130) | (213, 108, 141) | (201, 98, 130) | 62.4 | 60.0 |
| centre building 480-640 | (75, 45, 53) | (76, 23, 41) | (76, 23, 41) | 35.9 | 35.9 |
| DAD building 600-700 | (80, 58, 48) | (54, 39, 42) | (54, 39, 42) | 41.7 | 41.7 |
| palm 700-840 | (91, 77, 62) | (48, 41, 33) | (48, 41, 33) | 51.3 | 51.3 |
| blue-glass 760-940 | (67, 60, 68) | (48, 52, 55) | (48, 52, 55) | 43.9 | 43.9 |
| blue-glass win 870-915,130-180 | (61, 60, 83) | (37, 47, 71) | (37, 47, 71) | 33.3 | 33.3 |
| blue-glass box 860-920,120-190 | (61, 60, 81) | (34, 44, 64) | (34, 44, 64) | 34.7 | 34.7 |
| blue rows246-302 | (105, 96, 146) | (109, 86, 124) | (109, 86, 124) | 57.5 | 57.5 |
| DIXON tower 950-1280 | (64, 50, 53) | (52, 43, 48) | (52, 43, 48) | 33.6 | 33.6 |
| DIXON sign 1150-1206,0-136 | (98, 90, 84) | (100, 93, 90) | (100, 93, 90) | 34.9 | 34.9 |
| hero car 230-560 | (71, 36, 39) | (68, 40, 38) | (68, 40, 38) | 40.0 | 40.0 |
| car red lamp 400-560,370-430 | (168, 108, 99) | (169, 106, 90) | (169, 106, 90) | 84.2 | 84.2 |
| plate 276-331,527-569 | (167, 136, 130) | (160, 144, 129) | (160, 144, 129) | 79.2 | 79.2 |
| road bottom-left | (51, 28, 29) | (49, 28, 28) | (49, 28, 28) | 24.9 | 24.9 |
| road bottom-mid | (26, 15, 14) | (32, 20, 22) | (32, 20, 22) | 19.1 | 19.1 |
| road bottom-right | (27, 20, 18) | (21, 12, 25) | (21, 12, 25) | 14.5 | 14.5 |
| near right 960-1280,360-720 | (50, 31, 29) | (17, 12, 25) | (17, 12, 25) | 29.5 | 29.5 |
| band 640-980,240-360 | (96, 82, 122) | (88, 69, 99) | (88, 69, 99) | 50.6 | 50.6 |

**Tower grid, strict 24 cells: 11/24** (R52 11/24). **Bay + crown rows 0-2: 10/18** (R52 10/18). Row 3 (covered, separate): r3c0 chDiff [-7.1, -6.8, -22.3]; r3c1 chDiff [-19.0, -19.8, -25.6]; r3c2 chDiff [-58.9, -40.8, -27.6]; r3c3 chDiff [-6.6, -5.4, -2.7]; r3c4 chDiff [19.5, 16.9, 20.2]; r3c5 chDiff [-53.4, -33.5, -24.2].

Rows 0-2 cells (R53 final): r0c0 (23, 28, 27) [-13.2, -2.6, -13.8]; r0c1 (37, 32, 35) [-13.6, -11.9, -7.1]; r0c2 (40, 35, 38) [-2.5, 1.8, 7.7]; r0c3 (47, 40, 40) [5.6, 5.0, 7.2]; r0c4 (100, 96, 94) [2.1, 4.4, 7.9]; r0c5 (74, 49, 46) [-1.6, 0.4, 2.0]; r1c0 (33, 32, 34) [-13.8, -8.1, 4.4]; r1c1 (57, 54, 40) [7.2, 12.6, 13.8]; r1c2 (53, 52, 39) [6.2, 14.6, 6.3]; r1c3 (51, 46, 41) [-1.5, 1.2, 0.4]; r1c4 (113, 109, 106) [-7.6, -5.4, -2.0]; r1c5 (84, 56, 50) [1.7, -0.3, 1.4]; r2c0 (41, 37, 34) [-24.7, -20.8, -11.5]; r2c1 (81, 71, 50) [3.3, 5.7, 10.9]; r2c2 (51, 43, 35) [-10.4, -7.5, -6.0]; r2c3 (51, 44, 40) [0.2, 1.3, -6.5]; r2c4 (53, 41, 42) [5.8, 5.2, 5.1]; r2c5 (80, 51, 44) [-1.5, 0.3, 0.5].

White check (R53 / R52): DIXON sign luma>200 1417 / 1417, frame clip254 0 / 0, OCEAN sign luma>200 3506 / 4554 max 203.1.

## 6. Release

- `APP_VERSION` 3.33.0 (`public/game.js`). ZIP **219,683,322 bytes** (209.5 MiB), sha256 `5c6d1e52030d32eab3b2e7e146b1dca5c1e56c0abb278dce4e0236b2d687e97e`. Download page `public/download/index.html` patched to Update 54 / v3.33.0 and live at https://vice-harbor-75dm0r.freebuff.site/download/.

## Files

- `shots/r53/numbers.json` (all numbers), `npc_merge.json`, `sign_probe.json`, `sign_det.json`, `blue_probe.json`, `tower_probe.json`, `frames/` (24), `probes/` (r53x_before/after, r53s_0/s_1, r53b_pre/env0/col1/col2/col3/rgh, r53t_face, r53g_*, r53z_*, r53y_*), `crops/` (r53_rig00..07). Logs: `build/logs/r53tiers1..3.out`, `r53npc4.out`, `r53det1280.out`, `r53det640.out`, `r53det_sh.out`, `r53bs2.out`, `r53zip.out`.
