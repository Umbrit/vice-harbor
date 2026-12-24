# Round 51 / Update 52 (v3.31.0) - evidence

Round 51 reverts the R32 actor merge in the shipped default (the gate now needs `localStorage.r50_merge=1`; `mergeRoot()` stays in the code behind that flag) and bumps to v3.31.0. It then probes: the R19 close-ped batch for the high tier, the tower grid cell cover, and working levers for the blue-glass and OCEAN sign regions. Nothing hidden, no actor or prop removed, no re-base, no gate/card/lookup, ref_b camera locked (`lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`).

## 0. Revert disclosure (first)
- The revert restores the R49 content and lands on the R49 values within noise, but these numbers sit over the R49 values:
  - 640 ref_a **70.857** (R49 70.853, +0.004); 640 ref_b **40.170** (R49 40.152, +0.018); 1280 ref_b **41.122** (R49 41.104, +0.018); 1280 ref_c **49.213** (R49 49.202, +0.011); 1280 ref_d **62.729** (R49 62.726, +0.003); band **50.57** (R49 50.54, +0.03); blue rows **57.5** (R49 57.48, +0.03); hero car **40.40** (R49 40.01, +0.38).
  - Land on R49: 640 ref_c 48.557 / ref_d 60.843; 1280 ref_a 72.457; rows 240-270/270-300/300-330/330-360 = 59.7 / 57.1 / 44.3 / 41.2 (R49 59.7/57.1/44.2/41.2); tower region 33.60 (R49 33.63); near right 29.50 (29.46); DAD 41.70 (41.70); plate 79.20 (79.23); blue-glass 43.80 (43.86); OCEAN sign 62.40 (62.38); tower grid 11/24.
  - Cause of the +0.00..+0.03: session-wide edge/AA drift of the same family as R48 vs R49 (R48 vs R49 frames: mean 0.226, 5587 px > 8 in rows 0-360; R51 vs R49: 5820 px > 8). Within R51 the three reps agree (spread <= 0.02 on most pairs).
  - Hero car 40.39: bimodal across reps in every round (R49 40.01/40.37/40.07; R50 40.02/40.28/40.00; R51 40.39/40.34; probe frame 40.27) - the car-light state; the probe-frame base frame reads 40.27 and the near-right 29.46.

## 1. Revert (shipped)
- `public/game.js`: `mergeActors` gate changed to `localStorage.getItem("r50_merge") === "1"` (default off); `mergeRoot()` in `public/round32.js` untouched, so merging needs `localStorage.r50_merge=1` only. `APP_VERSION = "3.31.0"; // Round 51 (Update 52)`.
- `public/round19.js`: default rendering unchanged; the R19 close-ped batch is in the file default OFF (`localStorage.r51_cb="1"` enables it). `public/round35.js`: material names `r35-palm2-crown` / `r35-palm2-trunk` (labels only). `public/round39.js`: `state.signK` (default [1,1,1] = no change). `public/round32.js`: `refPick` returns more material fields (probe only).

### Pairs (24 frames new from final code, 3 reps each)
| res | pair | R51 mean | reps | spread | R50 | R49 line | verdict |
|---|---|---|---|---|---|---|---|
| 640 | ref_a | **70.857** | 70.857/70.857/70.857 | 0.0000 | 70.857 | 70.853 | OVER +0.004 |
| 640 | ref_b | **40.170** | 40.165/40.164/40.183 | 0.0186 | 40.169 | 40.152 | OVER +0.018 |
| 640 | ref_c | **48.557** | 48.557/48.557/48.557 | 0.0000 | 48.549 | 48.566 | MET |
| 640 | ref_d | **60.843** | 60.843/60.843/60.843 | 0.0000 | 60.852 | 60.851 | MET |
| 1280 | ref_a | **72.457** | 72.457/72.457/72.457 | 0.0000 | 72.455 | 72.458 | MET |
| 1280 | ref_b | **41.122** | 41.125/41.121/41.119 | 0.0059 | 41.120 | 41.104 | OVER +0.018 |
| 1280 | ref_c | **49.213** | 49.213/49.213/49.213 | 0.0000 | 49.211 | 49.202 | OVER +0.011 |
| 1280 | ref_d | **62.729** | 62.729/62.729/62.729 | 0.0000 | 62.730 | 62.726 | OVER +0.003 |

Band rows 240-360 x 640-980: **50.57** (R50 50.48, R49 50.54, line 50.55). Rows 240-270 / 270-300 / 300-330 / 330-360: 59.7 / 57.1 / 44.3 / 41.2 (R49 59.7/57.1/44.2/41.2).

### Regions (1280 ref_b r1)
| region | ref mean | R51 mean | R51 MAD | R50 MAD | all-bodies line |
|---|---|---|---|---|---|
| hotel wall upper | (131, 50, 70) | (123, 52, 64) | 57.1 | 57.1 | 57.14 |
| hotel wall mid | (146, 65, 99) | (169, 60, 90) | 59.9 | 59.9 | 59.93 |
| OCEAN VIEW sign | (201, 98, 130) | (213, 108, 141) | 62.4 | 62.4 | 62.38 |
| centre building 480-640 | (75, 45, 53) | (76, 23, 41) | 35.9 | 35.9 | 35.89 |
| DAD building 600-700 | (80, 58, 48) | (54, 39, 42) | 41.7 | 41.7 | 41.60 |
| palm 700-840 | (91, 77, 62) | (48, 41, 33) | 51.3 | 51.3 | 51.27 |
| blue-glass 760-940 | (67, 60, 68) | (48, 52, 55) | 43.8 | 43.9 | 43.85 |
| blue rows246-302 | (105, 96, 146) | (109, 86, 124) | 57.5 | 57.4 | 57.49 |
| DIXON tower 950-1280 | (64, 50, 53) | (52, 43, 48) | 33.6 | 33.7 | 33.63 |
| DIXON sign 1157-1205 | (109, 102, 96) | (111, 105, 101) | 39.5 | 39.5 | 39.50 |
| hero car 230-560 | (71, 36, 39) | (69, 40, 39) | 40.4 | 40.0 | 39.99 |
| car red lamp 400-560,370-430 | (168, 108, 99) | (169, 106, 90) | 84.2 | 84.2 | 84.18 |
| plate 276-331,527-569 | (167, 136, 130) | (160, 144, 129) | 79.2 | 79.2 | 79.23 |
| road bottom-left | (51, 28, 29) | (49, 28, 28) | 24.9 | 24.9 | 24.87 |
| road bottom-mid | (26, 15, 14) | (32, 20, 22) | 19.1 | 19.1 | 19.05 |
| road bottom-right | (27, 20, 18) | (21, 12, 25) | 14.5 | 14.5 | 14.46 |
| near right 960-1280,360-720 | (50, 31, 29) | (17, 12, 25) | 29.5 | 29.6 | 29.43 |

Grid strict: **11/24** (R50 11/24).

## 2. High tier <= 560
- Three separate fresh runs of the high-tier harness (`build/research/sc_r36_tiers.cjs`, fresh app start each, ship levers, camera unchanged): high calls **583 / 576 / 608** (R49 571/579/568; R50 559/576/546; target 560). Logs `build/logs/r51tiers1..3.out`.
- Step 1 (R19 close-ped batch) was coded (`public/round19.js`: one `CLOSE_MAT`, `cbAdopt`/`cbBuild`/`cbTick`, one combined `SkinnedMesh` `r51-close-batch`, same skeleton per part, non-indexed, vertices = tris x 3, default OFF behind `localStorage.r51_cb="1"`) and probed at the high-tier camera `[8.35, 2.58, 17.98]` (`build/research/sc_r51_ht.cjs` -> `build/logs/r51_ht_after.out`, `build/logs/r51_q.out`):
  - World state at that camera: camera `[8.35, 2.58, 17.98]`; all 91 R18 actor groups report `g.visible = 0` (round18 tick hides actors with d >= 82 m from the camera; the actors stand at x 195-210) -> `lod()` reports actors close 0 / rig 91; city peds close 1 / imp 43.
  - Batch readout: `cb {on:true, parts:92, active:1, verts:6884, tris:2295, srcTris:2295, builds:5, err:null, mesh:true, meshVerts:6884, meshTris:2294.67, meshCast:false, meshVis:true, bones:17}` - 1 active part (one city ped within the 26 m close band), 2295 tris = 2295 source tris (no duplication), nothing else drawn by the batch because no R18 actor group is visible at that camera. Frame info in that probed state: 387 calls, 309 in-frustum groups (short-warm state, not the settled tier state).
  - Result: at the high-tier camera the 44 r19-close-ped rigs, the 39 face-kit parts and the 27 9-part rig meshes are not drawn (their actor groups are hidden), so merging them cannot lower the high-tier call count. No crop MAD can be measured for a merge that draws nothing there. The batch is therefore shipped default OFF and not claimed. Steps 2 (face-kit) and 3 (three 9-part rigs) were not attempted. The R32 ref_b actors were not touched.

## 3. Tower grid 24/24 (11/24, no cell probe kept)
| cell | ren R,G,B | ref R,G,B | chDiff R,G,B | cell MAD | verdict |
|---|---|---|---|---|---|
| r0c0 | 22.6, 27.5, 27.3 | 35.9, 30.1, 41.1 | -13.2, -2.6, -13.8 | 14.72 | LOST |
| r0c1 | 36.8, 32.2, 34.7 | 50.4, 44.0, 41.7 | -13.6, -11.9, -7.1 | 21.59 | LOST |
| r0c2 | 40.3, 34.7, 38.5 | 42.7, 32.9, 30.8 | -2.5, +1.8, +7.7 | 13.25 | WIN |
| r0c3 | 46.7, 40.5, 39.6 | 41.1, 35.4, 32.4 | +5.6, +5.0, +7.2 | 12.98 | WIN |
| r0c4 | 100.3, 96.3, 93.6 | 98.2, 91.9, 85.7 | +2.1, +4.4, +7.9 | 33.70 | WIN |
| r0c5 | 74.2, 49.1, 45.9 | 75.9, 48.6, 43.9 | -1.6, +0.4, +2.0 | 29.00 | WIN |
| r1c0 | 32.6, 31.8, 34.0 | 46.5, 39.9, 29.6 | -13.8, -8.1, +4.4 | 14.72 | LOST |
| r1c1 | 56.7, 53.6, 39.8 | 49.4, 41.0, 26.1 | +7.2, +12.6, +13.8 | 25.49 | LOST |
| r1c2 | 52.9, 52.3, 38.8 | 46.7, 37.6, 32.5 | +6.2, +14.6, +6.3 | 18.03 | LOST |
| r1c3 | 51.3, 45.9, 40.8 | 52.8, 44.7, 40.4 | -1.5, +1.2, +0.4 | 24.83 | WIN |
| r1c4 | 113.2, 108.9, 105.6 | 120.8, 114.2, 107.6 | -7.6, -5.4, -2.0 | 42.36 | WIN |
| r1c5 | 84.4, 55.9, 49.9 | 82.7, 56.2, 48.6 | +1.7, -0.3, +1.4 | 40.33 | WIN |
| r2c0 | 40.7, 37.2, 33.7 | 65.4, 57.9, 45.2 | -24.7, -20.8, -11.5 | 22.09 | LOST |
| r2c1 | 81.1, 71.4, 49.9 | 77.8, 65.7, 38.9 | +3.3, +5.7, +10.9 | 44.30 | LOST |
| r2c2 | 51.1, 42.8, 34.6 | 61.6, 50.4, 40.7 | -10.4, -7.5, -6.0 | 25.34 | LOST |
| r2c3 | 51.4, 43.9, 39.6 | 51.2, 42.7, 46.1 | +0.2, +1.3, -6.5 | 15.07 | WIN |
| r2c4 | 53.3, 41.0, 41.8 | 47.5, 35.8, 36.7 | +5.8, +5.2, +5.1 | 12.76 | WIN |
| r2c5 | 80.0, 51.4, 44.5 | 81.5, 51.1, 44.1 | -1.5, +0.3, +0.5 | 28.97 | WIN |
| r3c0 | 84.9, 71.4, 70.4 | 92.0, 78.2, 92.7 | -7.1, -6.8, -22.3 | 57.54 | LOST |
| r3c1 | 53.4, 44.8, 43.5 | 72.3, 64.6, 69.1 | -19.0, -19.8, -25.6 | 44.30 | LOST |
| r3c2 | 21.3, 24.5, 31.9 | 80.1, 65.2, 59.4 | -58.9, -40.8, -27.6 | 45.11 | LOST |
| r3c3 | 47.4, 40.5, 43.3 | 54.1, 45.9, 46.0 | -6.6, -5.4, -2.7 | 24.43 | WIN |
| r3c4 | 62.4, 46.9, 50.2 | 42.8, 30.1, 30.0 | +19.5, +16.9, +20.2 | 23.76 | LOST |
| r3c5 | 46.2, 35.1, 33.9 | 99.6, 68.6, 58.1 | -53.4, -33.5, -24.2 | 56.77 | LOST |

Covering object per cell (raycast `r32.refPick`, ship state, first solid hit, 9 points per cell; wire lines skipped; `shots/r51/picks.json`):

- r0c0: r43-tower-face 5, r31-towers 3, r32-palms 1
- r0c1: r43-tower-face 7, r31-towers 2
- r0c2: r43-tower-face 6, r31-towers 3
- r0c3: r43-tower-face 6, r31-towers 3
- r0c4: r35-sign 9
- r0c5: r43-tower-face 7, r31-towers 2
- r1c0: r31-towers 5, r43-tower-face 3
- r1c1: r43-tower-face 5, r32-palms 3
- r1c2: r43-tower-face 4, r32-palms 1, r18-cables 1
- r1c3: r43-tower-face 4, r31-towers 2
- r1c4: r35-sign 4
- r1c5: r43-tower-face 3
- r2c0: r43-tower-face 6, r31-towers 3
- r2c1: r31-towers 5, r43-tower-face 3, r32-palms 1
- r2c2: r43-tower-face 5, Casual_Man_Body 2, r32-palms 1
- r2c3: r43-tower-face 5, r31-towers 4
- r2c4: r43-tower-face 5, r31-towers 3, r18-cables 1
- r2c5: r31-towers 1
- r3c0: Head 5, Casual_Woman_Body 4
- r3c1: r43-tower-face 4, r31-towers 2, Head 2
- r3c2: Head 5, Casual_Man_Body 3, r31-towers 1
- r3c3: r31-towers 5, r43-tower-face 4
- r3c4: r43-tower-face 6, r31-towers 3
- r3c5: Business_Woman_Body 3, r43-tower-face 3, r18-lamp-globes 1

No cell probe was kept this round: zero of the 12 target cells were probed with a lever, so the grid stays 11/24. The cover list above is the map for the next round: the bays and heads are covered by `r43-tower-face` (`r43-tower-stone-mesh` / `r43-tower-lit-mesh`), `r31-tower-dixon` (col #302a29), `r32-palm-crowns` and the foreground actor bodies (row 3).

## 4. Blue-glass and OCEAN sign: covering objects first, then levers
Raycast through the region sample pixels in the ship state (`r32.refPick`; `shots/r51/probes.json` -> picks, log `build/logs/r51_levers.out`):

| region | pixel | covering object | parent | material | type | colour | dist | hit |
|---|---|---|---|---|---|---|---|---|
| blue-glass | 850,120 | Mesh | r35-palm2 | r35-palm2-crown | MeshStandardMaterial | #ffffff | 24.03 | [196.79, 6.72, 47.45] |
| blue-glass | 800,80 | Mesh | r33-palm | (unnamed) | MeshStandardMaterial | #8a7a64 | 22.64 | [195.42, 7.72, 49.41] |
| blue-glass | 800,170 | Mesh | r33-palm | (unnamed) | MeshStandardMaterial | #8a7a64 | 22.05 | [195.53, 4.83, 49.36] |
| blue-glass | 880,70 | r18-wire |  | (unnamed) | LineBasicMaterial | #12161a | 23.17 | [197.26, 8.62, 48.79] |
| blue-glass | 900,190 | Mesh | Head | (unnamed) | MeshStandardMaterial | #34323e | 2.20 | [200.1, 1.71, 68.45] |
| blue-glass | 850,40 | r18-wire |  | (unnamed) | LineBasicMaterial | #12161a | 22.98 | [196.87, 8.69, 49.09] |
| blue-glass | 770,120 | Mesh | r35-palm2 | r35-palm2-trunk | MeshStandardMaterial | #ffffff | 22.42 | [194.49, 6.52, 49.56] |
| blue-glass | 930,120 | r31-tower-dixon | r31-towers | (unnamed) | MeshStandardMaterial | #302a29 | 51.97 | [198.29, 12.38, 19.86] |
| OCEAN sign | 280,263 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.81 | [193.66, 1.53, 66.45] |
| OCEAN sign | 200,260 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.41 | [193.66, 1.55, 67.26] |
| OCEAN sign | 360,262 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 8.40 | [193.66, 1.55, 65.43] |
| OCEAN sign | 240,250 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.60 | [193.66, 1.66, 66.87] |
| OCEAN sign | 320,275 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 8.07 | [193.66, 1.4, 65.99] |
| OCEAN sign | 280,240 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.83 | [193.66, 1.78, 66.43] |
| OCEAN sign | 280,290 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.80 | [193.66, 1.24, 66.48] |
| OCEAN sign | 180,280 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 7.33 | [193.66, 1.36, 67.45] |
| OCEAN sign | 390,245 | r42-ocean-sign |  | r42-ocean-sign | MeshBasicMaterial | #f9f1f0 | 8.71 | [193.66, 1.78, 64.95] |

### Levers (probe frames 1280 ref_b, `shots/r51/probes/r51l_*.png`, log `build/logs/r51_levers.out`)
| stage | lever | OCEAN mean / MAD | blue-glass mean / MAD | palm MAD | blue rows MAD | tower MAD | band MAD | whole-frame MAD |
|---|---|---|---|---|---|---|---|---|
| r51l_base | base (no lever) | (213, 108, 141) / 62.38 | (44, 47, 47) / 42.83 | 51.12 | 57.48 | 33.63 | 50.56 | 41.0686 |
| r51l_ocr | signK red 0.8778 | (215, 106, 142) / 62.85 | (44, 47, 47) / 42.83 | 51.12 | 57.48 | 33.63 | 50.56 | 41.0960 |
| r51l_ocrg | signK red 0.8778, green 0.8145 | (215, 98, 144) / 63.79 | (44, 47, 47) / 42.83 | 51.12 | 57.48 | 33.63 | 50.56 | 41.1050 |
| r51l_ocrgb | signK red 0.8778, green 0.8145, blue 0.8381 | (216, 98, 130) / 64.29 | (44, 47, 47) / 42.83 | 51.12 | 57.48 | 33.63 | 50.56 | 41.1748 |
| r51l_blue1 | palm2 crown [3.6,2.7,2.5] trunk [1.35,1.12,1.45] crownEm 1.3 | (213, 108, 141) / 62.38 | (46, 49, 48) / 43.28 | 51.68 | 57.48 | 33.63 | 50.56 | 41.0891 |
| r51l_blue2 | palm2 crown [4.8,2.95,3.3] trunk [1.8,1.2,1.7] crownEm 1.6 | (213, 108, 141) / 62.38 | (48, 50, 49) / 43.62 | 52.03 | 57.48 | 33.63 | 50.57 | 41.0992 |
| r51l_combo | signK rgb + palm2 blue2 | (216, 98, 130) / 64.29 | (48, 50, 49) / 43.62 | 52.03 | 57.48 | 33.63 | 50.57 | 41.1865 |

- **OCEAN sign (target 201,98,130 from 213,108,141; red down first):** the covering mesh is `r42-ocean-sign`, material `r42-ocean-sign` (MeshBasicMaterial, 1024x240 canvas map, colour #f9f1f0) at 9 of 9 sample pixels (dist 7.3-8.7 m). Lever: `r39.set({signK:[r,g,b]})` on that material colour (`0.95*k0, 0.88*k1, 0.87*k2`). Red 0.8778: mean 213,108,141 -> 215,106,142 (MAD 62.38 -> 62.85) - the red channel does NOT come down (it rose +2, the same direction as R50's 0.945 probe); green 0.8145: G 106 -> 98 (target 98) MAD 63.79; blue 0.8381: B 144 -> 130 (target 130) MAD 64.29. Green and blue reach their targets on the named mesh; red does not, and the region MAD rises. Not kept (signK stays [1,1,1]).
- **Blue-glass (target 67,60,68 from 48,52,55):** the region is NOT drawn by a glass facade. The 8 sample pixels are covered by the palm in front: `Mesh` under `r35-palm2` with material `r35-palm2-crown` (1 px) and `r35-palm2-trunk` (1 px), `Mesh` under `r33-palm` with unnamed material #8a7a64 (instanced trunks, 2 px), `r18-wire` LineBasicMaterial (2 px), the foreground R35 actor `Head` (#34323e hair, 1 px), and far `r31-tower-dixon` (#302a29, 1 px). Lever on the named mesh: `r35.setTune({palm2:{crown,trunk,crownEm}})`: crown [3.6,2.7,2.5] trunk [1.35,1.12,1.45] crownEm 1.3 -> blue-glass mean 44,47,47 -> 46,49,48, MAD 42.83 -> 43.28, palm MAD 51.12 -> 51.68; crown [4.8,2.95,3.3] trunk [1.8,1.2,1.7] crownEm 1.6 -> 48,50,49, MAD 43.62, palm MAD 52.03. It moves the mean only 4 units of the 23 needed and raises both region MADs. Not kept (palm2 tune = r39 values [2.6,2.4,1.7], crownEm 1.0).
- Probe frame method note: probe base frame reads whole-frame MAD 41.069 and blue-glass mean 44,47,47 (palm foliage AA), the deterministic harness frame 41.122 and 48,52,55; compare before/after only inside the probe run (same path, acc 2 via savePhoto).

## 5. Shipped / probed and reverted / left
- Shipped: revert of the R32 merge default (mergeRoot kept behind `localStorage.r50_merge=1`), v3.31.0 zip (219,678,875 bytes, sha256 d9c3bc5cadd2c8ffaec991d05141fc95ff57aa67616909b351ad2a0ce8ade9c1), download page Update 52, GitHub release v3.31.0.
- Probed and reverted / left off: R19 close-ped batch (`r51_cb=1` opt-in; no draw at the high-tier camera), OCEAN sign red lever (G and B work, R does not), palm2 blue-glass lever (mean +4, MAD worse).
- Left: high tier <= 560 (three runs 583 / 576 / 608; the 44 close-ped rigs are not drawn at that camera; face-kit and 9-part rigs untried); tower grid 24/24 (11/24, no cell probe kept; cover map above); OCEAN red channel (201,98,130 not reached; G 98 and B 130 reached on `r42-ocean-sign`); blue-glass (67,60,68 not reached - palms, wires, actor head and far tower cover it); hero car 40.39 vs 40.01 (car-light state); DAD 41.69 vs 41.60; near right 29.46; band 50.57 vs 50.48/50.55.
