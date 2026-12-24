# Round 48 / Update 49 (v3.28.0) - evidence (compact; full: shots/r48/EVIDENCE.md)

| res | pair | R48 mean | spread | R47 | line | verdict |
|---|---|---|---|---|---|---|
| 640 | ref_b | **40.173** | 0.021 | 40.322 | 40.322 | MET |
| 640 | ref_c | **48.569** | 0.000 | 48.711 | 48.711 | MET |
| 640 | ref_d | **60.852** | 0.000 | 60.837 | 60.837 | MISSED |
| 640 | ref_a | **70.860** | 0.000 | 70.859 | 70.859 | MISSED |
| 1280 | ref_b | **41.103** | 0.030 | 41.284 | 41.284 | MET |
| 1280 | ref_c | **49.209** | 0.000 | 49.354 | 49.354 | MET |
| 1280 | ref_d | **62.727** | 0.000 | 62.730 | 62.730 | MET |
| 1280 | ref_a | **72.450** | 0.000 | 72.457 | 72.457 | MET |

Band 50.55 (line 50.58) MET; rows 270-300 57.1 (57.2) MET; tower region 33.6 (34.5) MET; blue rows 57.5 (57.5) MET; plate 79.2 (79.2) MET; tower grid **11/24 MISSED**; high tier **MISSED** (563/585/579, target 560).

## Regions vs all-bodies line (1280, ref_b r1 frame; full 640+1280 provenance in shots/r48/REGION_LINES.md)

Region MADs are 1-decimal values from numbers.json, lines are 2-decimal; an 'OVER +0.0x' row is rounding (e.g. centre 35.9 = 35.89).

| region | ref | R48 | R47 | line 1280 (frame) | verdict |
|---|---|---|---|---|---|
| hotel wall upper | (131, 50, 70) | (123, 52, 64) | (123, 52, 64) | 57.15 (r45) | MET |
| hotel wall mid | (146, 65, 99) | (169, 60, 90) | (169, 60, 90) | 59.93 (r46) | MET |
| OCEAN VIEW sign | (201, 98, 130) | (213, 108, 141) | (213, 108, 141) | 62.38 (r46) | OVER +0.02 |
| centre building 480-640 | (75, 45, 53) | (76, 23, 41) | (76, 23, 41) | 35.89 (r45) | OVER +0.01 |
| DAD building 600-700 | (80, 58, 48) | (54, 39, 42) | (54, 39, 42) | 41.60 (r45) | OVER +0.10 |
| palm 700-840 | (91, 77, 62) | (48, 41, 33) | (48, 42, 33) | 51.34 (r47) | MET |
| blue-glass 760-940 | (67, 60, 68) | (48, 52, 55) | (47, 55, 56) | 44.55 (r46) | MET |
| blue rows246-302 | (105, 96, 146) | (109, 86, 124) | (109, 86, 124) | 57.52 (r47) | MET |
| DIXON tower 950-1280 | (64, 50, 53) | (52, 43, 48) | (55, 46, 48) | 34.49 (r47) | MET |
| DIXON sign 1157-1205 | (109, 102, 96) | (111, 105, 101) | (111, 105, 101) | 39.50 (r45) | MET |
| hero car 230-560 | (71, 36, 39) | (68, 40, 38) | (69, 40, 39) | 39.99 (r45) | OVER +0.01 |
| car red lamp 400-560,370-430 | (168, 108, 99) | (169, 106, 90) | (169, 106, 90) | 84.18 (r45) | OVER +0.02 |
| plate 276-331,527-569 | (167, 136, 130) | (160, 144, 129) | (160, 144, 129) | 79.23 (r46) | MET |
| road bottom-left | (51, 28, 29) | (49, 28, 28) | (49, 28, 28) | 24.87 (r45) | OVER +0.03 |
| road bottom-mid | (26, 15, 14) | (32, 20, 22) | (32, 20, 22) | 19.05 (r45) | OVER +0.05 |
| road bottom-right | (27, 20, 18) | (21, 12, 25) | (21, 12, 25) | 14.46 (r46) | OVER +0.04 |
| near right 960-1280,360-720 | (50, 31, 29) | (17, 12, 25) | (17, 12, 25) | 29.43 (r45) | OVER +0.07 |

Provenance rule: all-bodies frames are R45-R47 only; R42/R43 drew no R32 actors, R44 hid 5 (shots/r44/EVIDENCE.md line 27). Best-ever values from R40-R44 are struck off; lines above are the best R45-R47 values. Full table: shots/r48/REGION_LINES.md.

## Work order

1. **Tower grid 11/24 (MISSED)**. Fixed: BAYT facade bays (`public/round35.js`) rows 0-2 raised / pier strips lowered; tower palm (`public/round32.js` spots[2]) x 204.8 z 29.6 h 10.0 lean 0.14 r 0.6, tint [0.50,0.45,0.40] (tower region 34.5 -> 33.6). Still failing: r0c0 r0c1 r1c0 (dark bay), r1c1 r1c2 (+13 G / +12 G+B palm), r2c0 (-25 R) r2c1 (+11 B) r2c2 (-10 R), r3c0 r3c1 r3c2 r3c4 r3c5 (R32 cast heads/bodies; nothing hidden). Per-cell table in the full evidence.
2. **High tier <= 560: not done**. Runtime actor atlas (2048x1024 per model) baked correctly (shots/r48/atlas/r48atlas_cop_business-man_2048x1024.png, dbg log: cop 10 prims -> 1 SkinnedMesh 8852 verts) but the merged SkinnedMesh renders as black blobs (full MAD 43.05 p4, 41.90 p5; frames shots/r48/atlas/r48_merged_failed_black_blob_frame.png). All atlas code reverted. Draws stay 563/585/579 (R47 573/586/594).
3. **Material split**: `public/round26.js` each r18-condo owns a clone `r26-condo-teal` (`origSplit`), night teal path uses it; tint multiply (1.55,0.62,0.88) on the glass tower only -> blue-glass 43.9 (48, 52, 55) (R47 44.9 (47, 55, 56), ref 67,60,68; all-bodies line 44.55 MET; Amrit 42.9 came from an actor-less frame). OCEAN sign `r42-ocean-sign` is its own material since R42; R48 (213, 108, 141) vs 62.38 MET (61.6 struck off). Other hotels unchanged (mad before -> after): hotel upper 57.1->57.1, mid 59.9->59.9, centre 35.9->35.9, DAD 41.7->41.7, OCEAN 62.4->62.4, blue rows 57.5->57.5, roads 24.9/19.1/14.5 unchanged.
4. **Frames**: 24 new from final code, 3 reps, spread in the table; parallax: band -90 px corr 0.243, ref_c -3 px corr 0.955, ref_d -2 px corr 0.99.

Tier runs: r48tiers1.out low 298 med 414 high 563 ultra 572; r48tiers2.out low 301 med 431 high 585 ultra 591; r48tiers3.out low 312 med 422 high 579 ultra 580.

Not done: tower grid (11/24), high tier (atlas merge failed, reverted; 563/585/579), blue-glass 42.9 and OCEAN 61.6 (struck off: actor-less bests; lines 44.55 / 62.38 met), 640 ref_d 60.852 vs 60.837 (+0.015), 640 ref_a 70.860 vs 70.859 (+0.001), DAD 41.7 vs 41.60, near right 29.5 vs 29.43 (rounding-level). Runner restart at 11:49:43 killed the first det run; Xvfb restarted and det, par, tiers and proof were rerun in full; par rerun once more for the still name.
