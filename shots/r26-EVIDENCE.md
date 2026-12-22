# Update 27 (v3.6.0) - "The worst reference and the night street": evidence

All numbers in this file are measured on this build VM (Linux, no GPU, SwiftShader software GL) from saved 1280 x 720 PNG frames unless a line says otherwise.
MAD = mean absolute difference of RGB at 640 x 360 against the four reference pictures: ref_a = ref_24.jpg (golden hour, 16.9 h), ref_b = ref_06.jpg (night, 21.6 h), ref_c = ref_11.jpg (dusk, 18.0 h), ref_d = ref_05.jpg (day beach, 12.5 h). Lower is better.
Band metrics per band: luma (0.2126 R + 0.7152 G + 0.0722 B on display sRGB), saturation, R/G, B/G.

## 0. Pictures and logs

| file | what it shows |
|---|---|
| `shots/r26_refd_diffmap.png` | ref_d diagnosis: game frame | reference frame | abs(diff) x 1.6 heat map, top 10 cells of 540 boxed (yellow / cyan) |
| `shots/r26_od_strip.png` | Ocean Drive day / golden hour / night (game, v3.6.0 defaults) above the references ref_d / ref_a / ref_b, with the night numbers printed |
| `shots/r26_evidence_mad.png` | full one-change-at-a-time MAD ledger, ref_d band table (before / after / ref), ref_b night band table (before / after / ref), probe calls |
| `shots/r26_bench/` | benchmark VM run: `ViceHarbor-benchmark.txt`, `.json`, 3 Ocean Drive PNGs (12 PNGs written in total: 4 tiers x 3 times of day) |
| `shots/r24/r26_od_day.png`, `r26_od_golden.png`, `r26_od_night.png` | Ocean Drive views, high tier, clear weather, 12.5 / 17.25 / 21.6 h |
| `shots/r24/r24mad_<variant>_ref_<a..d>.png` | all MAD frames: b0, v1sand, v2day, v3cloud, v3c, v4condo, v4b, v5dim, v5d0, n1, n2, nc1..nc6, ship |
| `build/logs/r26_refd_diag.out`, `r26_refd_topcells.json` | diagnosis table and the 540-cell difference list |
| `build/logs/r26_mad_*.out` | raw Electron logs of every MAD run (variant lines, errors `[]`, `done`) |
| `build/logs/r26_probe.out` | budget probe log |
| `build/logs/r26_bench2.out` | benchmark VM run stdout (contains the SOFTWARE RENDERER line) |
| `build/logs/r26_views.out` | Ocean Drive views run log |
| `build/logs/r26_build.out`, `build/out/build-summary.json` | v3.6.0 zip build output (bytes, SHA-256) |
| `build/logs/r26_upload.out` | zip upload to the site storage (30 parts, complete, HEAD 200) |

## 1. ref_d diagnosis (v3.5.0, no tuning)

Baseline reproduced first with all round-26 levers off: b0 = 73.05 / 55.25 / 62.99 / 101.85 (live v3.5.0: 73.08 / 55.24 / 62.95 / 101.76; run noise +-0.1).
Diagnosis frame: ref_d frame of the v3.5.0 (u26) run, `shots/r24/r24mad_u26_ref_d.png` (12.5 h, cloudy weather), 1280 x 720.

### 1.1 Five-band table (game v3.5.0 vs reference)

| band | game luma | game sat | game R/G | game B/G | ref luma | ref sat | ref R/G | ref B/G | d luma | d sat | d(R/G) | d(B/G) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| sky | 0.563 | 0.503 | 0.66 | 1.11 | 0.719 | 0.249 | 0.93 | 1.07 | -0.156 | +0.254 | -0.27 | +0.04 |
| far buildings | 0.532 | 0.400 | 0.76 | 1.04 | 0.649 | 0.255 | 1.10 | 0.92 | -0.117 | +0.145 | -0.34 | +0.12 |
| mid buildings | 0.462 | 0.350 | 0.95 | 1.01 | 0.494 | 0.291 | 1.14 | 0.89 | -0.032 | +0.059 | -0.19 | +0.12 |
| street | 0.370 | 0.409 | 1.05 | 0.83 | 0.689 | 0.206 | 1.10 | 0.92 | -0.319 | +0.203 | -0.05 | -0.09 |
| pavement | 0.227 | 0.582 | 1.27 | 0.68 | 0.794 | 0.159 | 1.07 | 0.93 | -0.567 | +0.423 | +0.20 | -0.25 |

All five bands are darker than the reference and more saturated; the lower the band, the worse (pavement luma -0.567, saturation +0.423).

### 1.2 Per-region difference map

30 x 18 cells over 1280 x 720 (540 cells). Top 10 worst cells (boxed in `shots/r26_refd_diffmap.png`, full list `build/logs/r26_refd_topcells.json`):

| cells | x (1280) | y (720) | game rgb | reference rgb | what is there |
|---|---|---|---|---|---|
| 1, 2, 4, 5, 10 | 608-660 | 96-208 | (2-13, 17-58, 21-47) | (195-236) | palm crown and tower against white cloud |
| 3, 8, 9 | 0-100 | 192-270 | (39-46, 35-43, 27-46) | (232-240) | palm and dark hotel against white cloud |
| 6, 7 | 1152-1216 | 608 | (48-50, 38-39, 21-22) | (241, 236, 227) | sand: dark brown vs sunlit sand |

### 1.3 Top five concrete causes, each with its number

1. **Sand albedo far too dark and brown.** Sand pixel (70, 54, 41): luma 0.223, sat 0.600; reference sand (199, 176, 157): luma 0.703, sat 0.243; reference sunlit sand (217, 209, 200): luma 0.825 / 0.794. Source: `assets/textures/sand/diff.jpg` mean rgb (130, 114, 91) x tint 0xffe8c8. Band proof: pavement luma -0.567, sat +0.423; cells 6, 7 (48-50, 38-39, 21-22) vs (241, 236, 227).
2. **Day sky too dark and too saturated.** Sky pixel (47-60, 161-169, 204-209) vs reference blue (129-146, 159-176, 198-208). Band proof: sky sat +0.254, luma -0.156, R/G 0.66 vs 0.93.
3. **Clouds too weak in cloudy weather.** Fraction of sky with luma > 0.90: game 0.000 vs ref 0.240 (luma > 0.80: 0.249 vs 0.374). Code: cloud light `cLit` x (0.42 + 0.58 x uSunVis); clouds cut uSunVis to 0.604. Diff-map proof: cells 1, 2, 4, 5, 10 and 3, 8, 9 (white cloud missing).
4. **Condo tower too dark and blue.** Condo patch (32, 64, 76): luma 0.228, sat 0.744; reference condo (172, 169, 165): luma 0.665, sat 0.106. Band proof: far buildings luma -0.117, R/G -0.34, sat +0.145.
5. **Cloudy weather dimmed the whole scene.** Sun x (1 - cloud x 0.42) = -23 % at cloud 0.604, hemisphere -10 %, exposure -0.05, sky x 0.84. Whole-frame mean luma 0.431 vs ref 0.669; median 0.29 vs 0.72. Left hotel row (87, 95, 96) luma 0.365; street band luma -0.319.

## 2. One change at a time, all four pairs

Code: `public/round26.js` (new: levers sand, condo, daySky, nightSky, cloudGain, cloudCov, cloudDim, nightFill, neonInt, neonCol, haloK, washK, poolK, streakK, lampPools, lampK, skyGainN; `__game.r26.set/state`), `public/round24.js` (`skyDay` override), `public/realism.js` (uClGain, uClCov, cloudy-daylight gate clW, nightFill block, `r26` state), `public/game.js` (sand mesh named `r7-sand`, R26 wiring, APP_VERSION 3.6.0).
Harness: `build/research/sc_r26_mad.cjs` (`R26_VARS`, `R26_PAIRS`, `R26_SHIP=1` uses module defaults).

| variant | ref_a | ref_b | ref_c | ref_d | decision |
|---|---|---|---|---|---|
| v3.5.0 shipped (live) | 73.08 | 55.24 | 62.95 | 101.76 | baseline |
| b0 neutral (levers off) | 73.05 | 55.25 | 62.99 | 101.85 | baseline reproduced |
| c1 sand | 73.09 | 55.30 | 62.91 | **74.87** | KEEP -26.98 |
| c2 + daySky | 73.02 | 55.29 | 62.91 | **73.51** | KEEP -1.36 |
| c3 = v3cloud (cloudGain 1.35, cloudCov 1.3, not yet gated: ref_c 64.14, +1.23) | 73.05 | 55.26 | 64.14 | 72.80 | gated |
| c3 = v3c (same, gated to cloudy daylight) | 73.05 | 55.26 | 62.84 | **72.02** | KEEP -1.49 |
| c4 = v4condo (pale colour, map kept) | 72.97 | 55.38 | 62.54 | 72.13 | not kept (ref_d +0.11) |
| c4 = v4b (pale, map = 0, colour 0xe8e2d6) | 73.07 | 54.85 | 65.67 | 71.42 | REVERT (ref_c +2.83) |
| c5 = v5dim (cloudDim 0.35) | 73.08 | 55.30 | 62.88 | **70.49** | KEEP -1.53 |
| c5b = v5d0 (cloudDim 0) | 73.07 | 55.27 | 62.79 | **69.80** | KEEP -2.22, best |
| n1 night sky (dark navy zenith, pink city glow at horizon) | 73.05 | 55.47 | 62.78 | 69.80 | KEEP (+0.20 ref_b) |
| n2 night sky darker | 73.89* | 56.24 | 63.01 | 70.22 | REVERT (+0.97 ref_b) |
| nc1 + neonCol 1, neonInt 0.55 | 73.27 | 54.43 | 62.65 | 69.63 | KEEP (-1.04 vs n1) |
| nc2 + nightFill 0.6 | 74.04* | 54.93 | 62.74 | 70.22 | REVERT (+0.50 ref_b) |
| nc3 + neon tint fades in with night + nightFill 0.35 | 73.18 | 54.62 | 62.64 | 69.81 | KEEP |
| nc4 + lampPools 1 | 74.01* | 54.68 | 62.76 | 70.04 | KEEP (+0.06 ref_b) |
| nc5 + haloK 1.2, washK 1.3, poolK 1.45, streakK 1.4 | 73.06 | 56.93 | 62.62 | 69.69 | REVERT (+1.73 ref_b) |
| nc6 + haloK 1.1, streakK 1.25 | 73.19 | 56.11 | 62.56 | 69.70 | REVERT (+1.43 ref_b) |
| **SHIP v3.6.0 (`R26_SHIP=1`, defaults, one run)** | **73.12** | **54.34** | **62.61** | **70.56** | SHIPPED |

\* second variant inside one Electron session: traffic has moved on, so the day pairs (ref_a, ref_d) drift up to +-0.8; ref_b is stable in the same situation. SHIP is one clean run of the module defaults. Sum over four pairs: v3.5.0 293.03 to v3.6.0 260.63 (-32.40).

Sand map (`setSand` in `public/round26.js`): 256 px canvas, base rgb(233, 225, 209) with grain, drift bands, ripples, shell bits; replaces the material map of mesh `r7-sand` (repeat 9 x 70).
Day sky keyframe (`skyDay`, display sRGB targets, ACES-inverted in round24): zenith 0.44, 0.56, 0.76 / mid 0.56, 0.67, 0.83 / horizon 0.80, 0.86, 0.92.
Cloud levers act only when cloud > 0 and in daylight: `clW = clamp(cloud / 0.35) * clamp((day - 0.35) / 0.5)`; `uClCov = 1 + (cloudCov - 1) * clW`; `uClGain = 1 + (cloudGain - 1) * clW`; `cdim = 1 - (1 - cloudDim) * clW` multiplies every cloudy dimming term. Clear weather and dusk/dawn keep the old values (ref_c 62.84 in c3 = 62.79 in c5b within noise).
Condo conflict: the same tower is teal glass in ref_c (dusk) and pale concrete in ref_d (day); the pale version wins ref_d -0.60 and ref_b -0.41 and loses ref_c +2.83, so `condo` stays 0.

### 2.1 ref_d bands after (v3.6.0 vs reference)

| band | game luma | game sat | game R/G | game B/G | ref luma | ref sat | ref R/G | ref B/G | d luma | d sat |
|---|---|---|---|---|---|---|---|---|---|---|
| sky | 0.622 | 0.344 | 0.82 | 1.05 | 0.719 | 0.249 | 0.93 | 1.07 | -0.097 | +0.095 |
| far buildings | 0.564 | 0.340 | 0.83 | 1.02 | 0.649 | 0.255 | 1.10 | 0.92 | -0.085 | +0.085 |
| mid buildings | 0.497 | 0.329 | 0.98 | 0.99 | 0.494 | 0.291 | 1.14 | 0.89 | +0.003 | +0.038 |
| street | 0.681 | 0.251 | 1.05 | 0.88 | 0.689 | 0.206 | 1.10 | 0.92 | -0.008 | +0.045 |
| pavement | 0.766 | 0.233 | 1.07 | 0.88 | 0.794 | 0.159 | 1.07 | 0.93 | -0.028 | +0.074 |

Before -> after: sky luma -0.156 -> -0.097, far -0.117 -> -0.085, mid -0.032 -> +0.003, street -0.319 -> -0.008, pavement -0.567 -> -0.028; pavement sat +0.423 -> +0.074. Still open: far buildings R/G 0.83 vs 1.10 (-0.27) and sky saturation +0.095.

## 3. Night street (ref_b frame and Ocean Drive views)

Changes kept (all in `public/round26.js` except the sky keyframe values which go through `round24`):
- night sky override (applied when night weight > 0): zenith (0.10, 0.095, 0.14), mid (0.22, 0.15, 0.19), horizon (0.46, 0.24, 0.26) - dark navy up, warm pink city glow at the horizon (was flat maroon 96, 38, 47 everywhere).
- neon keeps its colour: all 13 sign materials with `userData.glow` get `emissive` lerped from the original colour to the tube glow colour and `emissiveIntensity = 0.14 + night x 2.3 x 0.55`; the fade-in factor `nt = clamp(night x 4)` keeps daytime and golden-hour signs unchanged (ref_a 73.27 -> 73.18 with the fade). The 12 halo discs are tinted to the tube glow colour.
- dark-blue night fill 0.35: when night > 0.05, fill light colour 0x4062a6, fill intensity + nightFill x night x 0.80, hemisphere + nightFill x night x 0.55, hemisphere colour lerps to 0x2c406e (max 0.7).
- lamp pools and wet streaks: group `r26-lamp-fx` with 11 warm ground pools (0xffd7a0 / 0xffd9a8, radial spill texture) + 11 wet streak planes, east lamps x 212.75 z = -2, 24, 50, 76, 102, 128 and west lamps x 194.55 z = 14, 40, 84, 108, 132; opacity = base x night x lampK; visible when night > 0.02.
- sign bleed stays at the round-18 levels (halo 0.42, wall wash 0.20, pool 0.34, streaks 1.0 x night); stronger bleed was tested and reverted (nc5, nc6).

### 3.1 ref_b night bands (v3.5.0 | v3.6.0 | reference)

| band | 3.5 luma, sat, R/G, B/G | 3.6 luma, sat, R/G, B/G | ref luma, sat, R/G, B/G | d luma 3.5 -> 3.6 |
|---|---|---|---|---|
| sky | 0.160, 0.620, 1.86, 1.15 | 0.137, 0.661, 2.36, 1.37 | 0.230, 0.469, 1.86, 1.16 | -0.070 -> -0.093 |
| far buildings | 0.227, 0.607, 1.48, 1.06 | 0.185, 0.677, 1.96, 1.27 | 0.311, 0.493, 1.67, 1.33 | -0.084 -> -0.126 |
| mid buildings | 0.200, 0.554, 1.37, 0.90 | 0.193, 0.576, 1.44, 0.95 | 0.224, 0.586, 1.75, 1.33 | -0.024 -> -0.031 |
| street | 0.164, 0.569, 1.09, 1.00 | 0.166, 0.586, 1.08, 1.06 | 0.153, 0.604, 1.76, 0.99 | +0.011 -> +0.013 |
| pavement | 0.182, 0.550, 2.10, 0.88 | 0.184, 0.555, 2.07, 0.93 | 0.092, 0.530, 1.71, 1.00 | +0.090 -> +0.092 |

ref_b MAD: 55.24 (v3.5.0) -> 54.34 (v3.6.0), -0.90. Trade-off: sky band R/G 1.86 -> 2.36 (overshoot +0.50) and saturation 0.620 -> 0.661; pavement band luma stays +0.092 too bright.

### 3.2 Night frame numbers (`shots/r24/r26_od_night.png`, 1280 x 720, sRGB)

- sky zenith rgb (55, 64, 93) luma 0.250; sky at horizon rgb (137, 96, 116) luma 0.415: horizon 1.66x brighter than zenith, warm pink (R/G 1.43) = city glow at the horizon.
- OCEAN VIEW neon pixels (R > 0.7, R - G > 0.25): 16,987 px, mean rgb (223, 63, 171); in the sign box the fraction with min(rgb) > 0.92 is 0.0074 (not blown to white).
- ref_b pair sign region (x 140-760, y 40-330): bright pixels (max > 180) mean rgb (216, 184, 175) in b0 -> (215, 103, 144) in nc1/ship. White pixels (max > 245): 0.0000 in both.
- lamp pools / wet streaks in the lower half: 4,019 warm pixels (R > 0.65, R - B > 0.2), mean rgb (214, 153, 148).
- day view: sky zenith rgb (188, 208, 229), sand rgb (234, 234, 235) - clear-weather sunlit sand, brighter than the cloudy ref_d (199, 176, 157). Golden hour view: hotel facade lit warm, sky rgb (187, 216, 222) at zenith.

## 4. Budget (same probe, `build/research/sc_r22_probe_d.cjs`, 1280 x 720 canvas, software GL)

| tier | frame calls (v3.6.0) | v3.4 baseline | budget | headroom | triangles |
|---|---|---|---|---|---|
| low | 288 | 295 | 514 | +226 | 497,610 |
| medium | 407 | 411 | 631 | +224 | 934,663 |
| high | 548 | 545 | 590 | +42 | 1,301,790 |
| ultra | 551 | 552 | 914 | +363 | 1,386,258 |
| clean standard | 549 | - | - | - | 1,370,054 |
| clean clean | 544 | - | - | - | 1,390,057 |

`build/logs/r26_probe.out`: errs `[]`, done. New in scene: 22 small additive ground planes (`r26-lamp-fx`), one 256 px sand canvas texture (replaces the sand albedo map on the beach mesh), no new city meshes.

## 5. Benchmark (real-PC tool): VM check under SwiftShader, NOT a GPU run

`bash build/research/run_r25_bench.sh --benchmark` -> exit 0; `build/pc-home/Documents/ViceHarbor-benchmark.txt` header:
`Vice Harbor v3.6.0 - real PC benchmark (2026-12-22T07:16:19.119Z)` ... `GPU (WebGL renderer): ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)` ... `Software renderer: YES - NOT A REAL GPU RUN`.
New stdout line (`desktop/main.cjs`): `[benchmark] renderer: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver) | SOFTWARE RENDERER - NOT A REAL GPU RUN` (printed when `r.software === true`, `r.environment.software === true`, or the renderer string matches swiftshader / llvmpipe / software; otherwise `| hardware GPU`).
Software numbers (low tier, 3 frames per stop, NOT real GPU numbers): Standard 0.4 fps, 2729.7 ms avg, 3984.6 ms worst, 333 calls (max 411); Clean 0.4 fps, 2688.4 ms avg, 2728.2 ms worst, 299 calls (max 300). Report, JSON and 3 Ocean Drive PNGs written (`shots/r26_bench/`). Real Windows numbers still need one `ViceHarbor.exe --benchmark` run on the PC.

## 6. v3.6.0 build and live checks

- zip: `build/out/ViceHarbor-Windows-x64.zip`, **219,531,502 bytes**, SHA-256 `d156662ea22c2662b8e1a0edef9bb050e3f1eaf1f32a2bab98fa3824cc5f1ace` (exe 250,922,496 bytes, SHA-256 `6c5e608d5ad6aabc47d95d1ff1769187f511c8d25a3c825ea8c06f47a2063391`, Electron 45.8.2, 202 entries).
- zip payload = local files: `public/game.js` 4c040fbf16c8, `public/round26.js` 2fea3cd4302f, `public/realism.js` 8153b7e5e18f, `public/round24.js` 5392a93442fd (SHA-256 prefixes, equal in zip and local); zip `game.js` has `APP_VERSION = '3.6.0'`, imports `round26.js`, has the R26 hook; zip `main.cjs` has the SOFTWARE RENDERER stdout line.
- live download page `https://vice-harbor-75dm0r.freebuff.site/download/`: HTTP 200, 69,619 bytes, contains `219,531,502 bytes (209.4 MiB)`, `Update 27 · v3.6.0`, SHA `d156662e...f1ace`.
- live zip: HEAD HTTP 200, `content-type: application/zip`, `content-length: 219531502`, etag `"1f30a4f32ab6bcadd30df977dafede7e-30"`; downloaded live file 219,531,502 bytes, SHA-256 `d156662ea22c2662b8e1a0edef9bb050e3f1eaf1f32a2bab98fa3824cc5f1ace` = build SHA.
- temporary upload relay removed: POST `/__upload/init` -> 404; `worker.js` has 0 occurrences of `__upload`; `build/upload-worker.js` and `build/upload-token.txt` deleted.
- GitHub: README.md and this file on `Umbrit/vice-harbor` main; release `v3.6.0` with no assets attached.

## 7. What was NOT proven

- Real Windows GPU frame rate, GPU model, driver, Windows build (no access to the PC this round; benchmark tool is the deliverable). All fps figures here are SwiftShader software numbers.
- One-to-one likeness of the neon street: the night reference ref_b is a different camera and street (car meet with people), so the Ocean Drive night view matches the look (neon colour, glow sky, blue shadows, lamp pools, wet streaks), not the layout.
- Crowd density, traffic density, people and car detail equal to the reference: still low-poly (the largest remaining gap on all four pairs).
- Real reflections: wet streaks and lamp streaks are additive ground planes and screen-space reflections, not ray-traced reflections.
- ref_d is under 75 (70.56) but not at the other pairs' level: far buildings remain 0.085 too dark and R/G -0.27, sky saturation +0.095, pavement saturation +0.074; cause 4 (pale condo towers) was reverted because of the ref_c conflict.
- Clear-weather day sand in the Ocean Drive day view clips near white (234, 234, 235); ref_d is cloudy, so this was not measured against a clear-weather day reference.
- Night sky band R/G 2.36 vs reference 1.86 (glow is pink); pavement band luma +0.092 over reference.
- The Windows exe was not launched on Windows this round; the zip payload was checked by file hash and the packaged payload was run under SwiftShader on Linux only.
