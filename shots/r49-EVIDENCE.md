# Round 49 / Update 50 (v3.29.0) - evidence (compact; full: shots/r49/EVIDENCE.md)

Final code has **no pixel change against R48**: four 1280 ref_b probes of tower bay fill, crown tint, cast lights and officer shirt all pushed a line up and were reverted. R49 adds the actor-count print, R44 hide re-run, call-group census, per-cell grid table, struck-off proof and a fresh full rerun.

## Pairs vs R49 lines (3 reps)
| res | pair | R49 | spread | R48 | line | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_b | **40.152** | 0.007 | 40.173 | 40.173 | MET |
| 640 | ref_c | **48.566** | 0.000 | 48.569 | 48.569 | MET |
| 640 | ref_d | **60.851** | 0.000 | 60.852 | 60.837 | MISS +0.014 |
| 640 | ref_a | **70.853** | 0.000 | 70.860 | 70.859 | MET |
| 1280 | ref_b | **41.104** | 0.030 | 41.103 | 41.103 | MISS +0.001 |
| 1280 | ref_c | **49.202** | 0.000 | 49.209 | 49.354 | MET |
| 1280 | ref_d | **62.726** | 0.000 | 62.727 | 62.727 | MET |
| 1280 | ref_a | **72.458** | 0.000 | 72.450 | 72.450 | MISS +0.008 |

## Band, tower, blue rows, plate
| item | R49 | line | verdict |
|---|---|---|---|
| band 240-360 | 50.54 | 50.55 | MET |
| rows 270-300 | 57.1 | 57.1 | MET |
| tower region | 33.60 | 33.6 | MET |
| blue rows | 57.50 (109, 86, 124) | 57.5 | MET |
| plate | 79.20 | 79.2 | MET |
| blue-glass | 43.90 (48, 52, 55) | 43.9 (quote 42.9) | MET / OVER +1.000 |
| OCEAN sign | 62.40 (213, 108, 141) | 62.4 (quote 61.6) | MET / OVER +0.800 |
| tower grid strict | 11/24 | 24/24 | MISSED |
| high tier 3 runs | 571 / 579 / 568 | <= 560 | MISSED |

Regions 1280 (R49 MAD vs all-bodies line): hotel wall upper 57.15 vs 57.14 OVER; hotel wall mid 59.93 vs 59.93; OCEAN VIEW sign 62.38 vs 62.38; centre building 480-640 35.91 vs 35.89 OVER; DAD building 600-700 41.70 vs 41.60 OVER; palm 700-840 51.26 vs 51.27; blue-glass 760-940 43.86 vs 43.85 OVER; blue rows246-302 57.48 vs 57.49; DIXON tower 950-1280 33.63 vs 33.63; DIXON sign 1157-1205 39.53 vs 39.50 OVER; hero car 230-560 40.01 vs 39.99 OVER; car red lamp 400-560,370-430 84.20 vs 84.18 OVER; plate 276-331,527-569 79.23 vs 79.23; road bottom-left 24.87 vs 24.87; road bottom-mid 19.05 vs 19.05; road bottom-right 14.46 vs 14.46; near right 960-1280,360-720 29.46 vs 29.43 OVER. Ref/R49 means per region in the full edition section 4.

Grid: r0: -13/-3/-14 -14/-12/-7 ok ok ok ok; r1: -14/-8/+4 +7/+13/+14 +6/+15/+6 ok ok ok; r2: -25/-21/-12 +3/+6/+11 -10/-8/-6 ok ok ok; r3: -7/-7/-22 -19/-20/-26 -59/-41/-28 ok +20/+17/+20 -53/-34/-24.

## Actor proof (full 9: cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean)
- Final code, printed from the scene at capture time (ref_b, shots/r49/actors.json, log build/logs/r49_actors.out): **9 of 9 drawn at capture time: cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean**.
- R44 hide state re-run live (TUNE.r44.hideN=5): **4 of 9 drawn (hidden: sitBoot, sitBonnet, bag, swim1, swim2)**.
- Capture-time prints exist only from R45 on. R40-R43 logs have no actor dump and the old builds are gone, so no capture-time count can be given for R40-R43. R44 = 4 of 9 drawn (five hidden) -> bodies genuinely missing -> R44 quotes stand. R42/R43 frames visibly draw 4 band figures against 6 in R48 (not zero as R46 said), so they are not proved full nine -> R42/R43 quotes stand. R40 pre-dates R32 actors -> quotes stand. Under the rule all 28 struck-off lines keep their quotes.

| struck-off line | res | round | frame id | crop | R32 actors drawn |
|---|---|---|---|---|---|
| hotel wall upper | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_hotel_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| hotel wall upper | 1280 | R44 | r44aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r44_hotel_1280.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| hotel wall mid | 640 | R43 | r43aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r43_hotel_640.png | not logged; 4 band figures visible, not proved 9/9 |
| hotel wall mid | 1280 | R42 | r42aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r42_hotel_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| OCEAN VIEW sign | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_OCEAN_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| OCEAN VIEW sign | 1280 | R42 | r42aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r42_OCEAN_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| centre building 480-640 | 640 | R42 | r42aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r42_centre_640.png | not logged; 4 band figures visible, not proved 9/9 |
| centre building 480-640 | 1280 | R42 | r42aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r42_centre_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| DAD building 600-700 | 640 | R40 | r40aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r40_DAD_640.png | not drawn (pre-R32) |
| DAD building 600-700 | 1280 | R40 | r40aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r40_DAD_1280.png | not drawn (pre-R32) |
| palm 700-840 | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_palm_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| palm 700-840 | 1280 | R44 | r44aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r44_palm_1280.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| blue-glass 760-940 | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_blue_glass_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| blue-glass 760-940 | 1280 | R42 | r42aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r42_blue_glass_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| DIXON sign 1157-1205 | 640 | R43 | r43aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r43_DIXON_640.png | not logged; 4 band figures visible, not proved 9/9 |
| DIXON sign 1157-1205 | 1280 | R43 | r43aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r43_DIXON_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| car red lamp 400-560,370-430 | 640 | R43 | r43aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r43_car_640.png | not logged; 4 band figures visible, not proved 9/9 |
| car red lamp 400-560,370-430 | 1280 | R40 | r40aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r40_car_1280.png | not drawn (pre-R32) |
| plate 276-331,527-569 | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_plate_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| plate 276-331,527-569 | 1280 | R44 | r44aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r44_plate_1280.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| road bottom-left | 640 | R43 | r43aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r43_road_640.png | not logged; 4 band figures visible, not proved 9/9 |
| road bottom-left | 1280 | R43 | r43aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r43_road_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| road bottom-mid | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_road_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| road bottom-mid | 1280 | R44 | r44aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r44_road_1280.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| road bottom-right | 640 | R42 | r42aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r42_road_640.png | not logged; 4 band figures visible, not proved 9/9 |
| road bottom-right | 1280 | R42 | r42aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r42_road_1280.png | not logged; 4 band figures visible, not proved 9/9 |
| near right 960-1280,360-720 | 640 | R44 | r44aft640_ship_ref_b_r1.png | shots/r49/actor_proof/r44_near_640.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |
| near right 960-1280,360-720 | 1280 | R44 | r44aft1280_ship_ref_b_r1.png | shots/r49/actor_proof/r44_near_1280.png | not logged; re-run 4/9 (hidden sitBoot, sitBonnet, bag, swim1, swim2) |

Sheets: shots/r49/actor_proof/round_r{40,42,43,44}_sheet.png and band_r42_r43_r44_r48.png.

## High tier and call groups
Runs: r49tiers1.out: {"low": 300, "medium": 413, "high": 571, "ultra": 576}; r49tiers2.out: {"low": 302, "medium": 415, "high": 579, "ultra": 584}; r49tiers3.out: {"low": 298, "medium": 422, "high": 568, "ultra": 573}.
Top call groups at high tier (material, meshes): (unnamed) 870, (unnamed) [skinned] 91, Sole_Black [skinned] 18, Strap_Black [skinned] 15, Steel [skinned] 14, Hair_Black [skinned] 14, Sole_White [skinned] 11, Leather_Black [skinned] 8, Skin_3 [skinned] 8, Sneaker_White [skinned] 8. Total visible meshes 1243. Atlas merge not retried; no props merged.

## Not done
1. Grid 24/24: final 11/24 (best probe 13/24). 2. High tier <= 560: still over; atlas merge not retried, no props merged. 3. Blue-glass lit value not raised (mean (48, 52, 55) vs (67, 60, 68)). 4. OCEAN mean not moved ((213, 108, 141) vs (201, 98, 130)). 5. DAD 41.70 / near right 29.50 / hero car 40.00 over their lines. 6. Pair lines missed by noise-level margins: 640 ref_d 60.851 vs 60.837, 1280 ref_b 41.104 vs 41.103, 1280 ref_a 72.458 vs 72.450.
Probes: p1 tint+OCEAN (blue-glass 44.37); p2 BAYT+lights (full 41.8756, band 54.15, grid 13/24); p3 (41.6396, 52.67, 37.36 tower, grid 13/24); p4 BAYT subset, R48 lights (41.3091, band 50.54, tower 35.03, hero 40.31, near right 29.58, grid 13/24). All reverted.
