# Vice Harbor

Vice Harbor v3.29.0 - Update 50. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 49 / Update 50 - actor-count proof, call groups, full rerun (no pixel change)

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No body removed, no head moved, no cell excluded.

- **No pixel change in R49**: four probes of tower bay fill, crown tint, cast lights and officer shirt each pushed full MAD, band, blue rows or tower region over a line and were reverted to R48 values. `public/round35.js` gains a read-only `callGroups()` diagnostic; `public/game.js` exposes it with `r44` on `__game.r35`; `APP_VERSION` 3.29.0.

- **Actor-count proof (`shots/r49/actor_proof/`, `shots/r49/actors.json`)**: final code prints 9 of 9 R32 actors drawn at capture time (cop, sitBoot, sitBonnet, phone, bag, swim1, swim2, walk, lean); the R44 hide state re-run live shows 4 of 9 drawn (sitBoot, sitBonnet, bag, swim1, swim2 hidden). For every struck-off line R40-R44: frame id, crop of that exact region, and what is known about the actor count. R40-R43 capture-time counts were never printed and cannot be recovered; R44 bodies were genuinely missing; so under the rule all 28 struck-off quotes stand. `shots/r49/REGION_LINES.md` lists best-ever and all-bodies lines.

- **High tier (`shots/r49/call_groups.json`)**: three fresh runs, high tier 571 / 579 / 568 calls; target <= 560 missed. Top call groups printed from the scene at high tier. Merged-atlas SkinnedMesh not retried (R48 attempt: `shots/r48/atlas/`); no static props merged.

- **Tower grid**: 11/24 strict at (64,50,53); per-cell table in `shots/r49/EVIDENCE.md` section 3. Best probe 13/24.

- **Not done**: tower grid 24/24 (11/24); high tier <= 560; blue-glass lit value (mean (48, 52, 55) against (67, 60, 68)); OCEAN sign mean ((213, 108, 141) against (201, 98, 130)); DAD 41.70 vs 41.60, near right 29.50 vs 29.43, hero car 40.00 vs 39.99; pair lines missed by noise-level margins: 640 ref_d 60.851 vs 60.837, 1280 ref_b 41.104 vs 41.103, 1280 ref_a 72.458 vs 72.450.

## Numbers (deterministic harness, 3 reps, 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| 640 | 70.853 | **40.152** | 48.566 | 60.851 |
| 1280 | 72.458 | **41.104** | 49.202 | 62.726 |

Lines: 640 ref_b 40.173, ref_c 48.569, ref_d 60.837, ref_a 70.859; 1280 ref_b 41.103, ref_c 49.209, ref_d 62.727, ref_a 72.450. Spread: 640 ref_a 0.000; 640 ref_b 0.007; 640 ref_c 0.000; 640 ref_d 0.000; 1280 ref_a 0.000; 1280 ref_b 0.030; 1280 ref_c 0.000; 1280 ref_d 0.000.

## Proof

- [shots/r49-EVIDENCE.md](shots/r49-EVIDENCE.md); full edition [shots/r49/EVIDENCE.md](shots/r49/EVIDENCE.md); frames shots/r49/frames (24); actor proof shots/r49/actor_proof; call groups shots/r49/call_groups.json; parallax shots/r49/par; lines shots/r49/REGION_LINES.md.

## Earlier releases

- v3.28.0 Update 49: honest all-bodies lines, split materials, tower region and band improved - [shots/r48-EVIDENCE.md](shots/r48-EVIDENCE.md)
- v3.27.0 Update 48: weather state per preset with real cloud geometry, all eight pairs at or below their lines - [shots/r47-EVIDENCE.md](shots/r47-EVIDENCE.md)
- v3.26.0 Update 47: blue-glass tower back to teal glass at night, real-world clouds with parallax, honest numbers with every actor visible - [shots/r46-EVIDENCE.md](shots/r46-EVIDENCE.md)
- v3.25.0 Update 46: band actors back, sphere-puff clouds, OCEAN sign and plate colour - [shots/r45-EVIDENCE.md](shots/r45-EVIDENCE.md)
- v3.24.0 Update 45: band cast and lights, tower stone/light pass, plate, ref_c/ref_d content - [shots/r44-EVIDENCE.md](shots/r44-EVIDENCE.md)
- v3.23.0 Update 44: merged road light, real kerb lamp, glyph tone path, real tower face, plate, band look-first - [shots/r43-EVIDENCE.md](shots/r43-EVIDENCE.md)
- v3.22.0 Update 43: car hero, cruiser light bar, OCEAN VIEW wall sign, tower/sign, road - [shots/r42-EVIDENCE.md](shots/r42-EVIDENCE.md)
- v3.21.0 Update 42: baseline restored, then road, band, tower, signs, car - [shots/r41-EVIDENCE.md](shots/r41-EVIDENCE.md)
- v3.20.0 Update 41 and earlier: see the releases page.
