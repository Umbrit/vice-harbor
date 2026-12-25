# Vice Harbor

Vice Harbor v3.33.0 - Update 54. Windows desktop app (Electron) and web build. Download: https://vice-harbor-75dm0r.freebuff.site/download/

## Round 53 / Update 54 - static NPC rig merge (high tier under 560); OCEAN sign own unlit tone path; blue-glass and tower bays probed

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no body or light hidden. `round39.js` `fl = 0.84` and the R52 rig-part LOD fix unchanged.

- **Step 1, static NPC rigs merged (shipped):** one SkinnedMesh per rig (one atlas, UV remap, skinIndex/skinWeight in bind space, same skeleton and bind matrix); player avatar and r35-root not merged. 8 rigs in shot (8-10 prims -> 1 each), merged tris == summed source tris, calls **360 -> 326**, triangles identical, crop MAD max 0.1496 (<= 0.5), whole MAD 0.0033. High tier three fresh runs **540 / 517 / 519** calls (target 560; R52 555/545/572).
- **Step 2, OCEAN sign own unlit tone path (shipped):** main mesh hidden (no bloom), overlay twin (MeshBasicMaterial, toneMapped:false) drawn after all post passes, colour 0.95/0.88/0.87 x k with k = [0.7705, 0.7547, 0.8631]. Sign mean (213, 108, 141) MAD 62.38 -> (201, 98, 130) MAD 60.05; whole-frame MAD 41.0924 -> 40.9892; outside the sign quad 21,584 px changed > 3 levels (R51->R52 baseline 30,417); near-white / near-red px outside the quad shifted > 3 levels: 305 / 5,377 (baseline 304 / 4,759); named regions mean shift <= 0.1 levels.
- **Step 3, blue-glass (probed, not shipped):** glass `r26-condo-teal` #9b93be, rough 0.25, metal 0.40, envI 1.2; env adds (12.6, 18.7, 32.9). Colour reached (61.20, 60.10, 83.21) but box MAD 33.26 -> 36.87 (rgh 37.01) and full blue-glass MAD 43.85 -> 45.74; left at R52; old (67,60,68) line covered.
- **Step 4, tower recessed bay geometry (probed and reverted):** recess 0.30 -> 0.62 m + jambs/soffit, no tint; r2c0 fixed, strict 11/24 -> 4/24, rows 0-2 10/18 -> 4/18, tower region 33.63 -> 38.76 (gate 33.60); `round35.js` back to R52.
- **Pairs (24 frames new, 3 reps):** 640 70.853 / 40.072 / 48.553 / 60.845; 1280 72.455 / 40.989 / 49.209 / 62.722. Band 50.56 (R52 50.57); rows 59.7 / 57.1 / 44.2 / 41.2; blue rows 57.50; tower 33.60; OCEAN 60.00; hero car 40.00; grid strict 11/24; rows 0-2 10/18; row 3 covered.
- **ZIP:** 219,683,322 bytes, sha256 `5c6d1e52030d32eab3b2e7e146b1dca5c1e56c0abb278dce4e0236b2d687e97e`. `APP_VERSION` 3.33.0. Evidence: [shots/r53/EVIDENCE.md](shots/r53/EVIDENCE.md) (compact: [shots/r53-EVIDENCE.md](shots/r53-EVIDENCE.md)).

## Round 52 / Update 53 (previous) - hero-car light state fixed; drawn-draw census; LOD rig-part fix; OCEAN, blue-glass and tower levers

Camera locked and unchanged: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No 2D card, no scaling to fit a picture, no screen-locked lookup, no camera-eye gate, no body or light hidden.

- **Step 1, hero-car light state (shipped):** cause `public/round39.js` `fl = 0.92 + 0.08 * Math.sin(performance.now() * 0.0021)` on the three `r39-taillamp` / `r39-taillamp-c` planes; fix `const fl = 0.84;`. Before: hero MAD [40.08, 40.2, 40.19, 39.99, 40.33, 40.01, 40.19] spread 0.344. After (3 fresh processes): hero MAD [39.98, 39.98, 39.98] spread 0.007 (<= 0.05); lamp quad means ['(78,43,41), (61,25,26), (53,21,23)'] identical.
- **Step 2, high tier:** three fresh runs **555 / 545 / 572** calls (target 560). Census at the gameplay camera [8.35,2.58,17.98]: 308 in-frustum meshes, 308 calls, 706,959 tris, 219 materials (top list in `shots/r52/EVIDENCE.md`, `shots/r52/census.json`). Kept: `round19.js` LOD rig-part leak fix (3 face-kit draws gone). Not merged: 10 R6/R7 NPC rigs added with `scene.add(ctl.root)` at 38-358 m with no LOD (~95 calls) - left for R53.
- **Step 3, OCEAN sign:** left; red floor is downstream of the sign material (finish pass S-curve + sat + shoulder, bloom). Numbers in EVIDENCE.
- **Step 4, blue-glass:** old (67,60,68) line covered and not measurable; new box 870,130,915,180 ref (61, 60, 83), cover `r18-condo` / `r26-condo-teal`. centre raycast `r18-condo` / `r26-condo-teal` (#9b93be, 89.6 m); lever x(3.2,1.75,1.40): win box mean (37,47,71)->(51,55,77) vs ref (61,60,83), MAD 33.25->33.34; box 860-920,120-190 MAD 34.69->34.42; whole-frame +0.048 -> not kept.
- **Step 5, tower grid:** strict 11/24; bay+crown rows 0-2 10/18 (row 3 excluded: foreground actor bodies). Levers: stone tint -> 9/24 (3 gains, 5 losses, tower 34.97 worse), key 520 -> no effect, lamp 4.0 -> 0 gains, tower 33.69; none kept.
- **Pairs (24 frames new, 3 reps):** 640 70.865 / 40.149 / 48.565 / 60.852 (R49 70.853 / 40.152 / 48.566 / 60.851); 1280 72.453 / 41.092 / 49.206 / 62.725 (R49 72.458 / 41.104 / 49.202 / 62.726). Band 50.57; rows 59.7 / 57.1 / 44.3 / 41.2; tower 33.60; blue rows 57.5; hero car 40.00; OCEAN 62.40; grid 11/24.
- **ZIP:** 219,680,426 bytes, sha256 `ee8a4b3d1fadb1d771687dd26eff0a3f0085c434f48a9fb5b5c930f1a403a7c8`. `APP_VERSION` 3.32.0.

## Numbers (deterministic harness, 3 reps, 24 frames new from final code; 640 / 1280)

| res | ref_a | ref_b | ref_c | ref_d |
|---|---|---|---|---|
| 640 | 70.865 | **40.149** | 48.565 | 60.852 |
| 1280 | 72.453 | **41.092** | 49.206 | 62.725 |

R49 lines: 640 ref_a 70.853, ref_b 40.152, ref_c 48.566, ref_d 60.851; 1280 ref_a 72.458, ref_b 41.104, ref_c 49.202, ref_d 62.726. Band 240-360 50.57 (R49 50.54, line 50.55); rows 240-270 59.7, 270-300 57.1, 300-330 44.3, 330-360 41.2; blue rows 57.5 (R49 57.48); tower region 33.60; near right 29.50; DAD 41.70; plate 79.20; hero car 40.00 (R51 40.40).

## Proof

- [shots/r52/EVIDENCE.md](shots/r52/EVIDENCE.md); frames shots/r52/frames (24; 3 reps per pair); crops shots/r52/crops (9); probes shots/r52/probes + probes.json + blue_probe.json (OCEAN, tower and blue-glass levers); flip proof shots/r52/flip + proof.json; census shots/r52/census.json; numbers shots/r52/numbers.json.

## Earlier releases

- v3.32.0 Update 53: hero-car light state fixed at the source, drawn-draw census, LOD rig-part leak fixed, OCEAN/blue-glass/tower levers probed - [shots/r52/EVIDENCE.md](shots/r52/EVIDENCE.md)

- v3.31.0 Update 52: R32 actor merge reverted by default; cover-first probes (high tier, tower cells, OCEAN sign, blue-glass) - [shots/r51/EVIDENCE.md](shots/r51/EVIDENCE.md)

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
