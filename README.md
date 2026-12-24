# Vice Harbor

Vice Harbor v3.31.0 - Update 52. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 51 / Update 52 - R32 actor merge reverted by default; cover-first probes (high tier, tower cells, OCEAN sign, blue-glass)

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No body removed, no mesh hidden, no cell excluded, no re-base, no gate/card/lookup.

- **Revert disclosure first:** the revert restores the R49 content and lands on R49 within noise, but 640 ref_a 70.857 (+0.004), 640 ref_b 40.170 (+0.018), 1280 ref_b 41.122 (+0.018), 1280 ref_c 49.213 (+0.011), 1280 ref_d 62.729 (+0.003), band 50.57 (+0.03), blue rows 57.5 (+0.03) and hero car 40.40 (R49 40.01, car-light variant) sit over the R49 values. Same family as the R48 vs R49 session edge drift; hero car bimodal in every round.
- **Shipped:** `public/game.js` merge gate `localStorage.r50_merge === "1"` (default off); `mergeRoot()` kept in `public/round32.js` behind that flag. `APP_VERSION` 3.31.0.
- **Pairs (24 frames new, 3 reps):** 640 70.857 / 40.170 / 48.557 / 60.843; 1280 72.457 / 41.122 / 49.213 / 62.729. Band 50.57; rows 59.7 / 57.1 / 44.3 / 41.2; tower 33.60; blue rows 57.5; DAD 41.70; near right 29.50; hero car 40.40; plate 79.20; blue-glass 43.80; OCEAN 62.40; grid 11/24.
- **High tier:** three fresh runs **583 / 576 / 608** calls (target 560). The R19 close-ped batch is coded in `public/round19.js` (one combined SkinnedMesh, `CLOSE_MAT`) default OFF (`localStorage.r51_cb=1`): at the high-tier camera [8.35, 2.58, 17.98] all 91 R18 actor groups are invisible (round18 hides actors d >= 82 m; city peds close 1 / imp 43), so the 44 close-ped rigs, 39 face-kit and 27 rig meshes are not drawn there; active parts 1, tris 2295 = source tris 2295 -> no gain, not kept. Face-kit and 9-part rig merges not attempted. R32 actors untouched.
- **Tower grid:** 11/24 strict; no cell probe kept. Cover map (raycast, 9 pts/cell, `shots/r51/picks.json`): `r43-tower-face`, `r31-tower-dixon`, `r32-palm-crowns`, row-3 actor bodies.
- **OCEAN sign (cover first):** 9/9 pixels covered by `r42-ocean-sign` / material `r42-ocean-sign`. `signK` lever: (213,108,141) MAD 62.38 -> red 0.8778 (215,106,142) 62.85 -> +green 0.8145 (215,98,144) 63.79 -> +blue 0.8381 (216,98,130) 64.29. G and B hit the targets; red does not come down -> not kept.
- **Blue-glass (cover first):** the 8 pixels are covered by the palm in front (`r35-palm2` crown/trunk, `r33-palm` trunks), `r18-wire`, an actor Head and far `r31-tower-dixon` - no glass. `palm2` tune lever: mean (44,47,47) -> (48,50,49) max; MAD 42.83 -> 43.62; palm MAD 52.03 -> not kept.
- **Not done:** high tier <= 560; tower grid 24/24; OCEAN (201,98,130) red; blue-glass (67,60,68); face-kit and 9-part rig merges.

## Numbers (deterministic harness, 3 reps, 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| 640 | 70.857 | **40.170** | 48.557 | 60.843 |
| 1280 | 72.457 | **41.122** | 49.213 | 62.729 |

R49 lines: 640 ref_a 70.853, ref_b 40.152, ref_c 48.566, ref_d 60.851; 1280 ref_a 72.458, ref_b 41.104, ref_c 49.202, ref_d 62.726. Band 240-360 50.57 (R49 50.54, line 50.55); rows 240-270 59.7, 270-300 57.1, 300-330 44.3, 330-360 41.2; blue rows 57.5 (R49 57.48); tower region 33.60; near right 29.50; DAD 41.70; plate 79.20; hero car 40.40.

## Proof

- [shots/r51-EVIDENCE.md](shots/r51-EVIDENCE.md); full edition [shots/r51/EVIDENCE.md](shots/r51/EVIDENCE.md); frames shots/r51/frames (24; revert_frames = copy of the same 24); crops shots/r51/crops (9); probes shots/r51/probes + probes.json (cover-first raycast, lever stages); picks shots/r51/picks.json (233 points); numbers shots/r51/numbers.json; lines shots/r51/REGION_LINES.md.

## Earlier releases

- v3.30.0 Update 51: R32 actor merge (one SkinnedMesh per actor, one material atlas), before/after crops, call groups - [shots/r50-EVIDENCE.md](shots/r50-EVIDENCE.md)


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
