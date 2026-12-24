# Vice Harbor

Vice Harbor v3.30.0 - Update 51. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 50 / Update 51 - R32 actor merge: one SkinnedMesh per actor, one material atlas

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No body removed, no mesh hidden, no cell excluded, no re-base, no gate/card/camera-pose lookup.

- **Shipped:** `public/round32.js` `mergeRoot()` bakes each of the nine R32 actors into one SkinnedMesh with one material atlas (base colour sRGB, tangent normal, roughness G / metalness B), remapped UVs (tiled UVs split on the integer grid), skinIndex/skinWeight in bind space, the same skeleton and bind matrix; the 64x64 fishnet tile is repeated inside its atlas region; a per-vertex env factor (`aEi`) keeps the R35 fishnet material envMapIntensity 1.0 against the 0.7 clone materials. `mergeActors()` runs at boot; `localStorage.r50_nomerge=1` turns it off (before/after proof). Primitives per actor before 10/8/10/8/8/8/9/9/10, after 1 each.
- **Merge proof (`shots/r50/merge_proof/`)**: base (merge off, same session) vs merged 1280 ref_b frame, whole-frame MAD 0.3390 (8188 px > 8 of 921,600); base full MAD 41.0948, merged 41.1115. Per-actor crop MAD (before | after | diff x4): cop 0.605; sitBoot 1.158; sitBonnet 0.243; phone 1.267; bag 0.575; swim1 0.820; swim2 0.708; walk 0.168; lean 0.279. Crop MAD <= 0.5 met for sitBonnet (0.243), walk (0.168), lean (0.279); not met for phone (1.267), sitBoot (1.158, overlaps phone), swim1 (0.820), swim2 (0.708), bag (0.575); cop projects off-frame left.
- **Actor count and call groups**: in-shot actor count on final code: **9 of 9 drawn** (cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean); R44 hide state re-run: hidden sitBoot, sitBonnet, bag, swim1, swim2. In-shot visible meshes before the merge 1239 (nine R32 actors in 80 primitives), after 1167 (nine skinned meshes; top groups (unnamed) 865; (unnamed) [skinned] 89; Sole_Black [skinned] 12; Hair_Black [skinned] 11; Strap_Black [skinned] 10; Steel [skinned] 9).
- **High tier**: three separate fresh runs **559 / 576 / 546** calls (R49 571/579/568; target <= 560 missed). The high-tier camera is the gameplay camera [8.35,2.58,17.98] (zone 0); the R32 actors are not in its frustum and their merge changes the high-tier count by 0. Remaining draws there: R19 close-ped rigs (44 skinned meshes), face-kit (39), three 9-part rigs (27), R28 high bodies (11), outer coats (10), unnamed city props; `dupGroups` finds 3 duplicate groups worth 7 draws.
- **Probed and reverted:** (1) blue-glass upper-floor gain in round36 `paintFacade` (fl<=4 r*1.50 g*1.20 b*1.33): blue-glass mean (48,52,55) unchanged, MAD 43.85 -> 43.85 (that facade does not draw the region in the ship state); (2) OCEAN sign red gain 0.945 in round39: mean (213,108,141) -> (215,106,142), MAD 62.38 -> 62.83; (3) crowd/ped merge (87 R18 crowd actors, 786 primitives + peds): tier-high 559-587, no gain, small diffs over the whole frame (full MAD 41.126 vs 41.111) - now opt-in off; (4) baked normal maps with flipY different from the base map: hero car 40.01 -> 40.38, crops unchanged. First naive merge (clamped UVs, no normal/roughness atlas) lost fishnet and stripes and was replaced before any count.
- **Tower grid**: 11/24 strict at (64,50,53); per-cell table in `shots/r50/EVIDENCE.md` section 3. No cell probe was run in R50.
- **Not done**: tower grid 24/24 (11/24); blue-glass (67,60,68) and OCEAN sign (201,98,130) means (one lever each tried, reverted); DAD 41.70 vs 41.60, near right 29.60 vs 29.43, hero car 40.00 vs 39.99 (no new lever; merge residual moves near right +0.14 and hero car +-0.01 vs R49); high tier <= 560; static prop instancing (`dupGroups` 3 groups, 7 draws); crop MAD <= 0.5 for phone, sitBoot, swim1, swim2, bag. Pair lines missed by noise-level/merge margins: 640 ref_d 60.852 vs 60.837, 1280 ref_a 72.455 vs 72.450, 1280 ref_b 41.120 vs 41.103, 1280 ref_d 62.730 vs 62.727; region lines: DIXON tower 33.70 vs 33.63, red lamp 84.20 vs 84.18, road BL 24.90 vs 24.87, road BM 19.10 vs 19.05, road BR 14.50 vs 14.46.

## Numbers (deterministic harness, 3 reps, 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| 640 | 70.857 | **40.169** | 48.549 | 60.852 |
| 1280 | 72.455 | **41.120** | 49.211 | 62.730 |

Lines: 640 ref_b 40.173, ref_c 48.569, ref_d 60.837, ref_a 70.859; 1280 ref_b 41.103, ref_c 49.354, ref_d 62.727, ref_a 72.450. Band 240-360 50.48 (line 50.55); rows 240-270 59.6, 270-300 57.0, 300-330 44.2, 330-360 41.1; blue rows 57.40 (line 57.49, improved); tower region 33.70 (line 33.63).

## Proof

- [shots/r50-EVIDENCE.md](shots/r50-EVIDENCE.md); full edition [shots/r50/EVIDENCE.md](shots/r50/EVIDENCE.md); frames shots/r50/frames (24); merge proof shots/r50/merge_proof; actors shots/r50/actors.json; crops shots/r50/crops; parallax shots/r50/par; lines shots/r50/REGION_LINES.md.

## Earlier releases

- v3.29.0 Update 50: actor-count proof from the scene, call groups of the high tier, per-cell tower grid table, full rerun, no pixel change - [shots/r49-EVIDENCE.md](shots/r49-EVIDENCE.md)

- v3.28.0 Update 49: honest all-bodies lines, split materials, tower region and band improved - [shots/r48-EVIDENCE.md](shots/r48-EVIDENCE.md)
- v3.27.0 Update 48: weather state per preset with real cloud geometry, all eight pairs at or below their lines - [shots/r47-EVIDENCE.md](shots/r47-EVIDENCE.md)
- v3.26.0 Update 47: blue-glass tower back to teal glass at night, real-world clouds with parallax, honest numbers with every actor visible - [shots/r46-EVIDENCE.md](shots/r46-EVIDENCE.md)
- v3.25.0 Update 46: band actors back, sphere-puff clouds, OCEAN sign and plate colour - [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md)
- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: hero car, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
