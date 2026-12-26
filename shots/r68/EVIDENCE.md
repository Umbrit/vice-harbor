# Round 68 (Update 69) - v3.48.0 evidence

Base: v3.47.0 (Update 68 / Round 67, `shots/r67/numbers.json`). Date: 2026-12-26. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no recolour of an unseen mesh, no screen-locked lookup, no gated card. No new PointLight on the flank. Every number below is from a rendered frame of the shipped code (`shots/r68/frames/r68f*`).

**Does the packaged app reach the menu?** Yes. The launch harness boots `build/out/linux-run/resources/app/web`, rsynced 1:1 from the shipped zip tree (`ViceHarbor-Windows-x64/resources/app/web`): index.html sha256 5722c0a869a121d0..., 0 lock strings, game.js referenced. Final run log `build/logs/r68launch_final.out`: window `viceharbor://game/index.html`, Ready in 33.6 s; waitReady ready true, go "Click to play"; menu title "Vice Harbor - Open-World Crime", button "Click to play", overlay display flex, hasLock false, lockText false; click -> overlay display none, game.js loaded, player at (7.5, 0, 12) in the city, HUD "$500 Bank $0 Harbor P9 - 12 / 48 ... 10:00 DOWNTOWN"; pause menu shows "PAUSED VICE HARBOR - v3.48.0"; console: console=71 errors=0 exceptions=0 logErrors=0 loadingFailed=0. Screenshots from this run: `shots/r68/launch_menu.png` (title screen, scrollY 0, no lock text), `shots/r68/launch_ingame.png`, `shots/r68/launch_pause.png`.

## Pairs (1280 and 640, four reference frames)

| res | pair | R67 | R68 | delta | within 0.20 of R67 |
|---|---|---|---|---|---|
| 1280 | ref_a | 72.499 | 72.497 | -0.002 | yes |
| 1280 | ref_b | 38.892 | 38.848 | -0.044 | yes |
| 1280 | ref_c | 49.207 | 49.204 | -0.003 | yes |
| 1280 | ref_d | 62.740 | 62.733 | -0.007 | yes |
| 640 | ref_a | 70.905 | 70.912 | +0.007 | yes |
| 640 | ref_b | 37.954 | 37.943 | -0.011 | yes |
| 640 | ref_c | 48.556 | 48.573 | +0.017 | yes |
| 640 | ref_d | 60.992 | 60.857 | -0.135 | yes |

whole1280 38.848 (R67 38.892, limit 38.692-39.092: ok); whole640 37.943 (R67 37.954, limit 37.754-38.154: ok); all eight pairs within 0.20 of R67: True.

## Gates (1280 ref_b final frame)

| gate | R67 | R68 | target | verdict |
|---|---|---|---|---|
| band | 48.51 | 48.11 | <= 48.51 | ok |
| blue rows 246-302 | 54.12 | 52.46 | <= 54.12 | ok |
| tower region | 32.73 | 32.73 | <= 32.73 | ok |
| strict grid | 12/24 | 12/24 | 12/24 | ok |
| blue-glass 760-940 | 43.13 | 43.23 | <= 43.13 | MISS |
| road bottom-right | 14.46 | 14.46 | <= 14.46 | ok |
| centre building 480-640 | 34.91 | 34.89 | <= 34.91 | ok |
| OCEAN VIEW sign region | 33.25 | 31.04 | <= 33.25 | ok |
| hotel wall upper | 56.42 | 56.42 | <= 56.45 | ok |
| hotel wall mid | 42.23 | 41.76 | <= 41.95 | ok |
| near right 960-1280,360-720 | 29.50 | 29.50 | <= 29.48 | MISS |
| blue box mean R | 80.6 | 99.5 | 76.6-100.6 | ok |
| blue box mean G | 104.6 | 112.3 | 90.0-114.0 | ok |
| blue box mean B | 185.2 | 194.2 | 178.8-202.8 | ok |
| blue box MAD | 55.96 | 51.19 | <= 54.50 | ok |
| old box mean R | 194.0 | 196.9 | 195.1-207.1 | ok |
| old box mean G | 100.4 | 102.6 | 92.6-102.6 | ok |
| old box mean B | 128.8 | 131.8 | 125.0-135.0 | ok |
| old box MAD | 33.25 | 31.04 | <= 30.00 | MISS |
| old box peak | (234,220,224) | (234, 220, 229) | <= 240 | ok |
| old box: px changed >3 outside the box (x100-460, rows 190-330) | - | 4671 | <= 200 | MISS |
| census identical runs | 10/10 | 10/10 | 10/10 identical | ok |
| frame calls | 381 | 381 | <= 530 | ok |

Blue box thirds (x760-800 / 800-840 / 840-880): L (117.7, 122.8, 202.4) M (101.4, 115.7, 204.2) R (79.3, 98.4, 176.1) vs reference L (118.6, 126.8, 202.6) M (99.3, 118.6, 208.3) R (48.0, 60.7, 161.4). R67 thirds were L (73.3, 94.0, 172.1) and R (89.3, 116.9, 199.6).

## Step 1 - test-build lock lifted for good

- `public/index.html`: the LOCK_FROM / LOCK_UNTIL block and the lock screen are removed (sha256 5722c0a869a121d0..., 18,329 bytes). The locked R67 copy is kept for the record as `build/r68/index_locked_v347.html`.
- The packaged `web/index.html` (stale, sha256 29bb1d09...) was the R67 blocker. `build/research/sync_web.sh` now copies `public/index.html` to `web/index.html` on every run and checks they are identical; `build/research/r68_zip.sh` rsyncs `public/` into the zip tree and fails if `web/index.html` differs from `public/index.html` or contains lock text. `build/out/linux-run/resources/app/web` is rsynced from the zip tree for the launch harness.
- Zip rebuilt at level 6 (see Step 5). Packaged app launched from the qa harness: reaches the menu, "Click to play" loads game.js, the city renders, no lock text (`shots/r68/launch_menu.png`, `launch_ingame.png`, `launch_pause.png`).

## Step 2 - blue box x760-880 y246-302

R67: box (80.6, 104.6, 185.2) MAD 55.96, band 48.51. The R67 flat flank panel was bright on the right and dark on the left: the wrong way round against the reference.

| trial | flank paint | box mean | box MAD | thirds L / M / R | band | blue rows |
|---|---|---|---|---|---|---|
| R67 (shipped) | flat flank panel 0x9f96c1 | (80.6, 104.6, 185.2) | 55.96 | - | 48.51 | 54.12 |
| t1 | curved flank shell + per-vertex R68_PAINT (16x8 grid): far too bright/bloomy (vertex colours render ~3x base); removed | (157.1, 158.9, 204.0) | 70.98 | - | - | - |
| t2 | 3 paint blocks bebo d3/a096c2/6a5c9c + officer/sign Step 3 edits (v1) | (97.8, 114.9, 188.1) | 53.07 | L (121.3, 131.4, 185.8) M (103.1, 121.0, 190.6) R (69.1, 92.4, 187.7) | 48.68 | 53.73 |
| t3 | blocks G pulled: bdaad0/a092be/6a52a0; lift A_G 0.04 A_B 0.26, lower ramp 1.30/0.16; slot recess wider | (96.0, 107.9, 187.0) | 53.01 | L (118.4, 122.9, 184.6) M (101.2, 114.3, 187.9) R (68.4, 86.5, 188.6) | 48.76 | 53.94 |
| t4 | blocks bcaae0/a094cc/8a7284 (R emissive 0.03); w872/w905 lifted | (99.5, 112.3, 194.2) | 51.22 | L (117.6, 122.7, 202.3) M (101.4, 115.7, 204.1) R (79.4, 98.5, 176.2) | 48.12 | 52.46 |
| t5 | w872/w905 reverted; R62T piping 84,72,160; A_G 0.02 A_B 0.18 | (99.5, 112.3, 194.2) | 51.27 | L (117.7, 122.8, 202.3) M (101.4, 115.7, 204.1) R (79.4, 98.5, 176.1) | 48.13 | 52.49 |
| t6 | t5 + torsoCol hem y<1.43 shadow colour (R fell to 194.4 below floor): reverted | (99.5, 112.4, 194.2) | 51.21 | L (117.8, 122.9, 202.4) M (101.4, 115.7, 204.1) R (79.4, 98.5, 176.2) | 48.12 | 52.47 |
| t7 | t5 + 2b red rect G 24->0 (old box G 102.7->99.8 ok, MAD 30.92): final uses G 12 | (99.5, 112.3, 194.2) | 51.31 | L (117.7, 122.8, 202.4) M (101.4, 115.6, 204.0) R (79.4, 98.5, 176.1) | 48.13 | 52.49 |
| t8 (final code) | t5 state with the lift/ring edits reverted to R67 (outside-box px 8727 -> 4671); top patch from row 232; 2b rect G 12; final | (99.5, 112.4, 194.2) | 51.24 | L (117.9, 123.0, 202.4) M (101.4, 115.7, 204.0) R (79.3, 98.5, 176.1) | 48.12 | 52.46 |

Shipped geometry (real 3D, hero-local x = -1.05 plane, three BoxGeometry 0.04 x 0.14 blocks along the car side, MeshStandardMaterial roughness 0.5, metalness 0): `r68-hero-flank-paint-L` z -1.970..-1.752 base 0xbcaae0, `-M` z -1.752..-1.534 base 0xa094cc, `-R` z -1.534..-1.310 base 0x8a7284 with emissive 0x1018b0 x 0.03 (L/M x 0.05). The R67 emissive lens mesh `r67-hero-flank-light` stays. No PointLight. Result: box mean (99.5, 112.3, 194.2) inside +/- 12 of (88.6, 102.0, 190.8), MAD 51.19 (gate <= 54.50, R67 55.96), L third now within 2.5 of the reference on every channel.
Trials that did not ship: the curved shell with a 16 x 8 per-vertex colour grid (R68_PAINT) rendered ~3x its base colours (box (157.1, 158.9, 204.0) MAD 70.98) - removed, the hook `__r68Paint` is gone. Paint blocks were then tuned by rendered response: G pulled (t2/t3), B raised on L/M and R lightened with lower emissive (t4) which also brought band 48.76 -> 48.12 and blue rows 53.94 -> 52.46.

## Step 3 - OCEAN VIEW old box (160, 232, 400, 295)

R67: mean (194.0, 100.4, 128.8), MAD 33.25, peak (234, 220, 224), 0 px changed outside the box. R68 final: mean (196.9, 102.6, 131.8) (all three channels inside target 201.1 +/- 6 / 97.6 +/- 5 / 130.0 +/- 5), MAD 31.04 (target <= 30, MISSED by 1.04), peak (234, 220, 229), 4671 px changed >3 outside the box in the sign neighbourhood (target <= 200, MISSED).

Edits that ship (all in `public/round39.js`, at source, no post pass):
- officer `r62-mid-figure`: radio / mic / epaulette / placket colours moved from the dark navy/belt tones to the polo tones (`K.navy` -> `K.polo`, `K.belt` -> `K.polo` / `K.poloHi`, `K.placket` -> `K.poloHi`) so more of the lit chest reads; the R67 lift at source (A 1.00 R / 0.12 G / 0.20 B, y band 0.76-1.62) is unchanged.
- `signTex` (canvas, drawn before the glyphs): lit top fascia band above the letters x336-392 rows 232-249 (saturated red gradient alpha 0.34 -> 0.0, G ignored in the colour so the pink error does not repeat); "spot" under the A alpha 0.85 -> 0.30 (it read pale grey); soft dark recess between N and V widened to x253-271 rows 257-277 at alpha 0.85 (ref (130, 4, 40)); R67 red rect tone G 24 -> 12 (rgb(255, 12, 48), alpha 0.18 unchanged).
- The camera-locked officer lift was NOT moved to a wider fade or a narrower shoulder in the end: those variants (A_G 0.02 / A_B 0.18, lower ramp 1.30/0.16, torso ring 0.100/0.152) raised the outside-box changed-pixel count to 8,700-9,400 because they alter the officer silhouette outside the box, so they were reverted to the R67 values.
- What the outside-box changes are (4,671 px > 3): the sign glow/bloom halo of the changed texture (rows 295-310 below the box and rows 210-232 above it, mostly 4-10 units) and the officer front torso at x145-160 (left of the box edge, the recoloured radio/placket face). This is the gate that is missed; the box mean gain is real and inside the target.

## Step 4 - the two small overs

- **hotel wall mid 42.23 -> 41.76** (gate <= 41.95): cause was the R68 red paint on the sign/officer spilling into the hotel wall region; with the final sign/officer edits it reads 41.76 (trial values 41.14-41.76 across t3-t8).
- **near right 29.50 -> 29.50** (gate <= 29.48): NOT fixed. Cause (measured): the region x1120-1180, rows 450-540 is the dark-coated figure and dark car body in our frame (pixels (0, 1, 4)) where the reference shows the lit yellow taxi (up to (248, 107, 80)) and wet road reflection; blocks there read -120..-200 R against the reference. It moves only with the global exposure (a whiter flank trial read 29.35, with the real flank 29.50), so no local change was made. Report: the gate misses by 0.02.

## Step 5 - census and delivery

| run | meshes | instances | calls | tris | groups | lampN | fc_max | frameInfoCalls | signature |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 2 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 3 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 4 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 5 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 6 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 7 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 8 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 9 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |
| 10 | 194 | 36 | 194 | 600852 | 100 | 252 | 381 | 265 | 144bee9b99d1ed47 |

Identical: True; signatures {'144bee9b99d1ed47': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]}; max frame calls 381 (limit 530); R67 was 194 / 36 / 194 / 600,852 / 100 / 252 / sig 144bee9b99d1ed47.

APP_VERSION 3.48.0 (`public/game.js`). Zip rebuilt at level 6: 223,191,604 bytes (212.9 MiB), sha256 `cf04c9d0e0f7ad126888881fd8fc9e35055eeb9262a500dcceee9df5979d9bb0`. Served zip: HTTP 200, 223191604 bytes, sha256 `cf04c9d0e0f7ad126888881fd8fc9e35055eeb9262a500dcceee9df5979d9bb0`, served match: True. Download page: HTTP 200, update 69 spans present: True. Upload relay removed: HTTP 404.

Changed files: `public/index.html` (lock removed), `public/game.js` (APP_VERSION 3.48.0), `public/round32.js` (R68 three-block flank paint), `public/round39.js` (officer colours, signTex patches, 2b rect tone), `public/download/index.html` (Update 69), `build/research/sync_web.sh` (index.html sync + drift check), `build/research/r68_zip.sh` (zip tree index.html cmp + lock-text check), plus R68 research scripts under `build/research/`.

Evidence files on main: `shots/r68/numbers.json`, `shots/r68/EVIDENCE.md`. The launch screenshots are in the workspace `shots/r68/` (`launch_menu.png`, `launch_ingame.png`, `launch_pause.png`).
