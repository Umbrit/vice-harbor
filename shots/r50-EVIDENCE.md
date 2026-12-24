# Round 50 / Update 51 (v3.30.0) - evidence (compact; full: shots/r50/EVIDENCE.md)

Round 50 ships the R32 actor merge: each of the nine R32 actors is one SkinnedMesh with one merged material atlas (base colour, normal, roughness/metalness), UVs remapped, skinIndex/skinWeight in bind space, same skeleton and bind matrix. Camera unchanged, nothing hidden, no re-base, no gate/card/lookup. Four probes were tried and reverted (blue-glass facade gain, OCEAN red gain, crowd/ped merge, normal-map flip bake).

## Pairs vs Round 50 lines (3 reps)
| res | pair | R50 | spread | R49 | line | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_b | **40.169** | 0.031 | 40.152 | 40.173 | MET |
| 640 | ref_c | **48.549** | 0.000 | 48.566 | 48.569 | MET |
| 640 | ref_d | **60.852** | 0.000 | 60.851 | 60.837 | OVER +0.015 |
| 640 | ref_a | **70.857** | 0.000 | 70.853 | 70.859 | MET |
| 1280 | ref_b | **41.120** | 0.023 | 41.104 | 41.103 | OVER +0.017 |
| 1280 | ref_c | **49.211** | 0.000 | 49.202 | 49.354 | MET |
| 1280 | ref_d | **62.730** | 0.000 | 62.726 | 62.727 | OVER +0.003 |
| 1280 | ref_a | **72.455** | 0.000 | 72.458 | 72.450 | OVER +0.005 |

## Band, rows, grid, regions
| item | R50 | line | verdict |
|---|---|---|---|
| band 240-360 | 50.48 | 50.55 | MET |
| rows 270-300 | 57.00 | 57.1 | MET |
| rows 300-330 | 44.20 | 44.2 | MET |
| blue rows | 57.40 [109, 86, 123] | 57.49 | MET |
| DIXON tower | 33.70 [52, 43, 48] | 33.63 | OVER +0.070 |
| blue-glass | 43.90 [48, 52, 55] | 43.85 | OVER +0.050 |
| OCEAN sign | 62.40 [213, 108, 141] | 62.38 | OVER +0.020 |
| DAD | 41.70 | 41.60 | OVER +0.100 |
| hero car | 40.00 | 39.99 | OVER +0.010 |
| near right | 29.60 | 29.43 | OVER +0.170 |
| tower grid strict | 11/24 | 24/24 | MISSED |
| high tier 3 runs | 559 / 576 / 546 | <= 560 | MISSED |

Regions 1280 (R50 MAD vs line): hotel wall upper 57.10 vs 57.14 holds; hotel wall mid 59.90 vs 59.93 holds; OCEAN VIEW sign 62.40 vs 62.38 OVER; centre building 480-640 35.90 vs 35.89 OVER; DAD building 600-700 41.70 vs 41.60 OVER; palm 700-840 51.30 vs 51.27 OVER; blue-glass 760-940 43.90 vs 43.85 OVER; blue rows246-302 57.40 vs 57.49 holds; DIXON tower 950-1280 33.70 vs 33.63 OVER; DIXON sign 1157-1205 39.50 vs 39.50 holds; hero car 230-560 40.00 vs 39.99 OVER; car red lamp 400-560,370-430 84.20 vs 84.18 OVER; plate 276-331,527-569 79.20 vs 79.23 holds; road bottom-left 24.90 vs 24.87 OVER; road bottom-mid 19.10 vs 19.05 OVER; road bottom-right 14.50 vs 14.46 OVER; near right 960-1280,360-720 29.60 vs 29.43 OVER.

Grid: r0c0 -13/-3/-14 FAIL | r0c1 -14/-12/-7 FAIL | r0c2 -2/+2/+8 ok | r0c3 +6/+5/+7 ok | r0c4 +2/+4/+8 ok | r0c5 -2/+0/+2 ok | r1c0 -14/-8/+4 FAIL | r1c1 +7/+13/+14 FAIL | r1c2 +6/+15/+6 FAIL | r1c3 -2/+1/+0 ok | r1c4 -8/-5/-2 ok | r1c5 +2/-0/+1 ok | r2c0 -25/-21/-12 FAIL | r2c1 +3/+6/+11 FAIL | r2c2 -10/-8/-6 FAIL | r2c3 +0/+1/-6 ok | r2c4 +6/+5/+5 ok | r2c5 -2/+0/+0 ok | r3c0 -7/-7/-22 FAIL | r3c1 -19/-20/-26 FAIL | r3c2 -59/-41/-28 FAIL | r3c3 -7/-5/-3 ok | r3c4 +19/+16/+20 FAIL | r3c5 -54/-34/-25 FAIL.

## Merge proof and actor count
- Before merge (in-shot `r35.callGroups()`, localStorage r50_nomerge=1): 1239 visible meshes, actors 9/9, primitives per actor 10/8/10/8/8/8/9/9/10. After merge (in-shot, final code): 1167 visible meshes, every R32 actor is 1 skinned mesh. Whole-frame base-vs-merged MAD 0.3390 (8188 px > 8).
- In-shot actor count, final code (`shots/r50/actors.json`, log build/logs/r50_actors.out): **9 of 9 drawn: cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean**; R44 hide state re-run: hidden sitBoot, sitBonnet, bag, swim1, swim2.
- Crop MAD before vs after per actor (150x240 box, locked ref_b camera; crops in shots/r50/merge_proof/crop_*.png): cop 0.605 (n/a off-frame); sitBoot 1.158 (OVER 0.5); sitBonnet 0.243 (OK); phone 1.267 (OVER 0.5); bag 0.575 (OVER 0.5); swim1 0.820 (OVER 0.5); swim2 0.708 (OVER 0.5); walk 0.168 (OK); lean 0.279 (OK). cop projects off-frame; sitBoot and phone overlap on screen.

## High tier and call groups
- Three separate fresh high-tier runs: 559 / 576 / 546 calls (R49 571/579/568; target <= 560). The high-tier camera is the gameplay camera [8.35,2.58,17.98] (zone 0); the R32 actors are not in its frustum, so merging them does not change its count. Counted draws there: R19 close-ped rigs (44 skinned meshes), face-kit (39), three unmerged 9-part rigs (27), R28 high bodies (11), outer coats (10), unnamed city props; `dupGroups` finds 3 duplicate groups (7 draws).

## Blue-glass and OCEAN sign
- Blue-glass 760-940 mean (48,52,55) vs (67,60,68), MAD 43.85: path `round36.js` paintFacade / `r36-bld-mat` (`r36-bld-face`, emissiveIntensity 0.82). Lever tried: fl<=4 gain r*1.50 g*1.20 b*1.33 -> probe r50bg1 mean before (48,52,55) after (48,52,55), MAD 43.85 -> 43.85 (no effect: that facade does not draw the region in the ship state). Reverted.
- OCEAN sign mean (213,108,141) vs (201,98,130), MAD 62.38: path `round39.js` `r42-ocean-sign` MeshBasicMaterial toneMapped=false canvas (face #d03656, shadow #ff6fa8). Lever tried: red gain 0.945 on the canvas -> probe r50bg1 mean before (213,108,141) after (215,106,142), MAD 62.38 -> 62.83 (worse). Reverted; green/blue not reached.

## Parallax
- 1.0 m lateral shift, same yaw/pitch/fov: band -90 px corr 0.241; ref_c -3 px corr 0.955; ref_d -2 px corr 0.99 (shots/r50/par/).

## Not done
- Tower grid 24/24 (11/24): no cell probe run this round; no cell was moved, none named as breaking a line.
- Blue-glass and OCEAN means: not reached; one lever each tried and reverted.
- DAD 41.60, near right 29.43, hero car 39.99: no new lever; near right +0.14 and hero car +-0.01 vs R49 from the merge residual (lean actor edge / sitBoot edge inside the boxes).
- High tier <= 560: not reached (R32 actors out of the high-tier frustum). Next: merge the R19 close-ped rig with the same atlas code.
- Crop MAD <= 0.5 met for sitBonnet (0.243), walk (0.168), lean (0.279); not met for phone (1.267), sitBoot (1.158), swim1 (0.820), swim2 (0.708), bag (0.575).
- Static duplicate prop instancing: `dupGroups` finds only 3 duplicate groups (7 draws); not implemented.
