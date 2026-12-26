# Round 67 (Update 68) - v3.47.0 evidence

Base: v3.46.0 (Update 67 / Round 66, `shots/r66/numbers.json`). Date: 2026-12-26. Camera locked: `lookOpts([200.26, 1.45, 70.63], [195.77, -0.028, 61.82], {fov: 62})`. No camera gate, no hiding, no scaling, no post overlay, no recolour of a mesh not seen.

**Was the packaged app launched?** Not to the menu. The packaged app (Electron folder build/out/linux-run, same app payload as the Windows zip tree build/out/ViceHarbor-Windows-x64) starts and opens its window on viceharbor://game/index.html, but the page shows the test-build lock screen: "VICE HARBOR TEST BUILD - This test build has locked and no longer works. Locked at 00:00 UK time on Saturday 19 December 2026. Unlock date: 1 January 2099 at 00:00 UK time (LOCK_UNTIL)." The packaged web/index.html (sha256 29bb1d099b94bf61...) carries LOCK_FROM 2026-12-19T00:00:00 and LOCK_UNTIL 2099-01-01T00:00:00 and never loads game.js while locked. This is unchanged from v3.46.0 and was not modified in Round 67. The harness renders use the same payload with LOCK_UNTIL set to 2026-12-18T00:00:00 in the harness copy only.

## Pairs (1280 and 640, four reference frames)

| res | pair | R66 | R67 | delta | within 0.20 of R66 |
|---|---|---|---|---|---|
| 1280 | ref_a | 72.497 | 72.499 | +0.002 | yes |
| 1280 | ref_b | 39.051 | 38.892 | -0.159 | yes |
| 1280 | ref_c | 49.222 | 49.207 | -0.015 | yes |
| 1280 | ref_d | 62.736 | 62.740 | +0.004 | yes |
| 640 | ref_a | 70.909 | 70.905 | -0.004 | yes |
| 640 | ref_b | 38.092 | 37.954 | -0.138 | yes |
| 640 | ref_c | 48.564 | 48.556 | -0.008 | yes |
| 640 | ref_d | 60.862 | 60.992 | +0.130 | yes |

whole1280 38.892 (R66 39.051, limit 38.851-39.251: ok); whole640 37.954 (R66 38.092, limit 37.892-38.292: ok); all eight pairs within 0.20: True.

## Named regions (1280 ref_b), limit = R65 + 0.03 (the limits named in the R67 brief)

band 48.51 (limit 48.73); blue rows 246-302 54.12 (limit 55.79); tower region 32.73; strict grid 12/24; blue box mean (80.6, 104.6, 185.2) vs target (88.6, 102.0, 190.8) +/- 12; box MAD 55.96 (target <= 54.50).

| region | R62 base | R67 | limit | delta | verdict | build mean | ref mean |
|---|---|---|---|---|---|---|---|
| hotel wall upper | 56.42 | 56.42 | 56.45 | +0.00 | ok | 120.9, 51.0, 63.7 | 130.8, 50.3, 69.7 |
| hotel wall mid | 41.92 | 42.23 | 41.95 | +0.31 | FAIL | 142.6, 64.0, 92.1 | 146.1, 64.8, 99.4 |
| OCEAN VIEW sign | 33.27 | 33.25 | 33.30 | -0.02 | ok | 194.0, 100.4, 128.8 | 201.1, 97.6, 130.0 |
| centre building 480-640 | 34.90 | 34.91 | 34.93 | +0.01 | ok | 69.5, 31.5, 44.8 | 75.5, 45.2, 53.1 |
| DAD building 600-700 | 41.16 | 41.19 | 41.19 | +0.03 | ok | 57.4, 39.9, 38.6 | 80.2, 57.9, 48.0 |
| palm 700-840 | 51.39 | 51.39 | 51.42 | +0.00 | ok | 46.9, 42.2, 43.7 | 91.3, 76.6, 61.9 |
| blue-glass 760-940 | 43.64 | 43.13 | 43.67 | -0.51 | ok | 50.3, 52.4, 49.2 | 66.5, 60.1, 68.2 |
| blue rows246-302 | 55.76 | 54.12 | 55.79 | -1.64 | ok | 109.6, 100.5, 148.7 | 104.9, 96.2, 146.1 |
| DIXON tower 950-1280 | 32.84 | 32.73 | 32.87 | -0.11 | ok | 48.9, 42.4, 47.9 | 64.3, 49.7, 52.5 |
| DIXON sign 1157-1205 | 38.17 | 38.17 | 38.20 | +0.00 | ok | 107.1, 103.6, 99.9 | 109.1, 101.8, 95.7 |
| hero car 230-560 | 39.99 | 39.98 | 40.02 | -0.01 | ok | 67.7, 39.7, 38.2 | 70.8, 35.9, 38.5 |
| car red lamp 400-560,370-430 | 84.23 | 84.15 | 84.26 | -0.08 | ok | 169.5, 105.8, 89.8 | 168.3, 108.2, 98.8 |
| plate 276-331,527-569 | 79.23 | 79.23 | 79.26 | +0.00 | ok | 159.8, 144.3, 129.3 | 167.1, 136.2, 130.0 |
| road bottom-left | 24.87 | 24.87 | 24.90 | +0.00 | ok | 48.7, 28.1, 28.0 | 51.2, 28.4, 29.2 |
| road bottom-mid | 19.05 | 19.05 | 19.08 | +0.00 | ok | 32.0, 20.2, 22.2 | 26.3, 14.8, 14.0 |
| road bottom-right | 14.46 | 14.46 | 14.49 | +0.00 | ok | 20.7, 11.7, 25.0 | 26.9, 20.4, 17.7 |
| near right 960-1280,360-720 | 29.45 | 29.50 | 29.48 | +0.05 | FAIL | 16.8, 11.8, 25.3 | 49.8, 31.2, 28.7 |

Regions over the limit: hotel wall mid, near right 960-1280,360-720 (15 of 17 ok). Delta is against the R62 base value shown; limit = R62 base + 0.03.

R67 targets, keep/miss: box in +/-12 of (88.6, 102.0, 190.8): kept; box MAD <= 54.50: MISS (55.96, +1.46); band <= 48.73: kept (48.51); blue rows <= 55.81: kept (54.12); tower <= 32.87: kept (32.73); grid 12/24: kept; near right <= 29.48: MISS (29.50, +0.02); road BR <= 14.49: kept (14.46); blue-glass <= 43.67: kept (43.13); hotel mid <= 41.95: MISS (42.23, +0.28); centre <= 34.93: kept (34.91); OCEAN VIEW sign <= 33.30: kept (33.25); old box R 195.1-207.1: MISS (194.0, -1.1); G 92.6-102.6: kept (100.4); B 125-135: kept (128.8); old box MAD <= 30: MISS (33.25); peak <= 240: kept (234, 220, 224).

## Step 1 - blue box x760-880 y246-302

R66: box (99.7, 114.3, 181.0), MAD 52.17, band 51.69.

1. **Test panel at three base colours** (hero flank, hero-local x -1.05, MeshStandardMaterial roughness 0.5 metalness 0): measured lit response (render 2, no PointLight): 0xc06060 -> (98.2, 30.1, 36.9); 0x90a0c8 -> (87.0, 74.1, 108.4); 0x50b090 -> (50.9, 139.3, 164.7).

2. **Levers that did not ship:** the flank PointLight 0x6a7cff 0.35 dist 1.1 (render 1) shifted the graded frame (hotel wall mid 41.97 -> 53.93, centre 34.90 -> 38.50) -> dropped; the real blue light ships as the emissive lens mesh `r67-hero-flank-light` at true depth (hero-local (-1.076, 1.215, -1.64)), no PointLight. A three-block gradient paint (render 7: L 0xbeb0d3 / M 0xada2d0 / R 0x836aaa) read box (104.9, 119.8, 192.2) MAD 53.47 - R and G out of the +/- 12 range, the right third is specular-bound and barely darkened -> reverted to render 6.

3. **Shipped flank paint:** one paint block `r67-hero-flank-paint` (BoxGeometry 0.04 x 0.14 x 0.66 at hero-local (-1.05, 1.29, -1.64)), base 0x9f96c1, emissive 0x1018b0 x 0.05, roughness 0.5, metalness 0. The block sits inside the box thirds: L (73.3, 94.0, 172.1), M (79.3, 103.1, 183.7), R (89.3, 116.9, 199.6).
4. **Hero glass trim ladder** (emissive of `M.glass`):

| glass emissive | box mean | band | note |
|---|---|---|---|
| 0x1a3cc4 x 0.98 (R66 shipped) | (99.7, 114.3, 181.0) | 51.69 | R66 final |
| 0x1a3cc4 x 0.80 | (78.7, 81.2, 103.3) | 58.75 | render 2, with 3 test panels (panel outputs dark) |
| 0x1a3cc4 x 0.62 | (68.7, 78.1, 196.8) | 51.90 | render 5, final panel 0x9781c8: band still over limit (side-window rows 290-312 too bright blue at hue 0x1a3cc4) |
| 0x0a1f66 x 0.62 (R65 glass) | (80.5, 104.5, 185.0) | 48.51 | render 6 = shipped |

Final: box (80.6, 104.6, 185.2), MAD 55.96, band 48.51, blue rows 54.12.

## Step 2 - OCEAN VIEW sign old box (160, 232, 400, 295)

R66: mean (186.9, 97.1, 129.0), MAD 33.27, peak (234, 220, 233), 0 px changed outside the box.

(a) **`r62-mid-figure` officer made light-responsive** by lifting the colours of the side that faces the sign at source (same geometry, same vertex layout): world direction to the sign (-0.767, -0.636), weight = side x height band (full y 1.12-1.32, 0 below 0.76 and above 1.62) + 0.08 x front; adds A = 1.00 R / 0.12 G / 0.20 B in linear vertex colour. Render 1-3 used an index bug (float indices oP..oP2 used as vertex indices) that wrote NaN past the officer and blackened the two women of the same mesh (hotel wall mid 48-52, centre 38.4); fixed and proven with the offline check `build/research/r67_midtest.cjs` (changed floats only in the officer range, no NaN). Render 4-7 numbers: render 1-3 (normal-based / height-weight, before the index fix) were invalid: the bug blackened the two women of r62-mid-figure (hotel wall mid 48.2-53.9, centre 38.4-38.5); render 4: index fixed, A 0.40/0.09/0.10, height (vy-0.86)/0.44 x clamp((1.42-vy)/0.22): officer cols +19.4 R, overshoot +106 R rows 285-300 (hand/hip) -> retuned; render 5: A 0.85/0.16/0.18, height (vy-1.15)/0.30 x clamp((1.45-vy)/0.20): hotel wall mid 42.12, old box (192.1, 100.9, 128.6) MAD 33.50; render 6-7 + final: A 1.00/0.12/0.20, height clamp((vy-0.76)/0.36) x clamp((1.62-vy)/0.30), side (-0.767, -0.636) r 0.26, front 0.08.

(b) **Red painted into signTex at source, above the opaque LIT fascia rects**: canvas rect 216..733 x 20..206 (= screen x 160..400, rows 232..295), fill rgb(255, 24, 48) at alpha 0.18, no post pass. The rect changed the old box only: old-box sign part x232-400: R66 (208.8, 95.2, 114.8) MAD 26.92 -> R67 (207.9, 98.3, 114.1) MAD 27.50 (ref (214.8, 94.2, 114.7)); the wall already sits near R saturation, so the red paint mostly lifts G (+3.1) and leaves R (-0.9) and B (-0.7)

Final old box: mean (194.0, 100.4, 128.8) vs target (201.1 +/- 6, 97.6 +/- 5, 130.0 +/- 5); MAD 33.25 (target <= 30); peak (234, 220, 224) (target <= 240); officer columns x160-232 rows 232-295 mean (135.6, 101.6, 162.2) MAD 48.06 in R66 -> (161.7, 105.5, 163.2) MAD 46.65 in R67 (ref (169.1, 105.3, 165.7)); on the 2649 lit officer pixels (final brighter than R66 by >4) R 107.3 -> 151.4 (ref 146.8), G 97.3 (ref 98.2), B 169.0 (ref 177.7); pixels changed outside the box in the sign neighbourhood (x100-460, rows 190-330) final vs the R66 proxy frame: 11064 (the officer lift at x100-232 plus the hero glass trim; the 2b rect itself writes only inside the box).

## Step 3 - census (ten fresh fixed-step runs)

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

Identical: True; signatures {"144bee9b99d1ed47": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]}; states {"walk": 44}; max frame calls 381 (limit 530); R66 was 194 / 36 / 194 / 600,852 / 100 / 252 / fc_max 381 / sig 144bee9b99d1ed47. Note: in the first pass one run (slot 9) differed from the others by 0.01 in the position of one far car ([2.5, -263.01] vs [2.5, -263.02]); that slot was run again fresh and read the common signature.

## Step 4 - packaged app launch

Two launches of the packaged v3.46.0 app payload on Xvfb :99, no harness variables:

- Launch 1 (07:36:09-07:43:09 UTC): window opened on `viceharbor://game/index.html`, title "VICE HARBOR TEST BUILD - locked"; 420 s wait for the game: ready=false, game=false, errs=[], zero console lines, zero exceptions; no menu.
- Launch 2 (07:44:03-07:48:07 UTC) with a click on the overlay and screenshots: same page, document.title "VICE HARBOR TEST BUILD - locked", overlay hidden, version null, errs [], 0 console messages; shots/r67/launch_menu.png and shots/r67/launch_ingame.png both show the lock screen: "VICE HARBOR / VICE HARBOR TEST BUILD / This test build has locked and no longer works. / Locked at 00:00 UK time on Saturday 19 December 2026. / Unlock date: 1 January 2099 at 00:00 UK time (LOCK_UNTIL)."

Cause: `web/index.html` (in public/, the zip tree and linux-run; sha256 29bb1d099b94bf617dd2f10a16094228cfcfc2996ed3a79c74b707a02cbdd896, saved as build/r67/index_packaged_locked.html) has a test-build lock script: LOCK_FROM = 2026-12-19T00:00:00 (UK), LOCK_UNTIL = 2099-01-01T00:00:00, and while now is in that range it hides the game UI, shows the lock screen and never loads game.js. Today (2026-12-26) it is locked. Earlier rounds never saw it because build/out/linux-run/resources/app/web/index.html was never synced from public/ (sync_web.sh copies the round files only), so the harness booted an older unlocked copy. Not changed in Round 67: the lock is a deliberate product switch, and lifting it is a decision for Amrit.

## Step 5 - delivery

APP_VERSION 3.47.0 (`public/game.js`). Zip rebuilt at level 6 from the shipped v3.46.0 zip tree: 223,191,304 bytes (212.9 MiB), sha256 `b8908ecfe10f09ec0b9ec51fd976353570b91afb0347154658d1644a0a188bb2`. Served zip: HTTP 200, 223191304 bytes, sha256 `b8908ecfe10f09ec0b9ec51fd976353570b91afb0347154658d1644a0a188bb2`, served match: True. Download page: HTTP 200, update 68 spans present: True. Upload relay removed: HTTP 404.

Evidence files on main: `shots/r67/numbers.json`, `shots/r67/EVIDENCE.md`.
