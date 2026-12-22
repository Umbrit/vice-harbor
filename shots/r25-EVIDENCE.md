# Update 26 (v3.5.0) - "The sky, and the real PC": evidence

Earlier updates are in `shots/v26-EVIDENCE.md`. Ship file `ViceHarbor-Windows-x64.zip`: **219,525,106 bytes**, SHA-256 `8360120a31389d38363191798fe6c2963649f05377894c8c0357ff157e74aed6` (zip payload `round24.js`, `round21.js`, `game.js`, `main.cjs`, `preload.cjs` byte-identical to the repo sources; live download checked: page 200 with 219,525,106 bytes and Update 26 / v3.5.0, HEAD content-length 219525106, downloaded zip SHA-256 = build SHA-256, `POST /__upload/init` 404).

## JOB A - the real Windows PC: NOT DONE on the Windows PC

The build machine is a Linux VM with no GPU (no `/dev/dri`; `ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero)), SwiftShader driver)`) and no access to Amrit's PC. So the packaged `ViceHarbor.exe` was NOT run on real hardware, and the Windows GPU name, driver version, Windows build, frame times and screenshots are NOT measured yet. Delivered instead: the packaged benchmark that collects all of it in one run.

- **`ViceHarbor.exe --benchmark`** (`desktop/main.cjs`, `desktop/preload.cjs`, `runRealPcBench` in `public/game.js`, shot stats in `public/round21.js`, described in the zip README.txt):
  - benchmark mode adds `disable-gpu-vsync` + `disable-frame-rate-limit` (real frame intervals, not refresh-capped); normal launches (no flags) unchanged, v-sync on;
  - route: 6 street stops (Downtown 10.5 h, Central 11.5 h, Harbor row 12.5 h, Beach promenade 15.0 h, Harbor Bridge 12.5 h, Docks 12.0 h), 60 frames per stop after 2 warm-up frames, low / medium / high / ultra x Standard / Clean = 8 rows, same route every row;
  - per row: avg, p95, worst, best frame time ms, fps avg, fps worst, CPU work per frame ms (rAF wrapper), draw calls avg + max, triangles, canvas size;
  - environment: WebGL renderer + vendor (`WEBGL_debug_renderer_info`), GPU devices + driver version + vendor (`app.getGPUInfo('complete')`), Windows build (`process.getSystemVersion`, `os.version()`, `os.release()`), Chromium GPU feature status (`getGPUFeatureStatus`), CPU, cores, RAM, display, Electron / Chromium versions, software-renderer flag;
  - screenshots: Ocean Drive camera (213.0, 2.25, 38.0) -> (203.4, 2.5, 74.0), fov 58, clear, at 13.0 h (day), 17.25 h (golden), 21.6 h (night) for each of the 4 tiers = 12 full-window 1280 x 720 PNGs `ViceHarbor-r25-oceandrive-<tier>-<day|golden|night>.png` with luma mean/std/min/max, saturation, aspect, bytes;
  - output: Documents/`ViceHarbor-benchmark.txt`, `ViceHarbor-benchmark.json`, PNGs; app closes itself after saving.
- **Pipeline test in this VM (SwiftShader, NOT a GPU run):** log `build/logs/r25_bench_vm2.out`, files `shots/r25_vm_bench/`, card `shots/r25_evidence_bench.png`. Report + 3 PNGs written, exit 0. Software mode runs 1 stop x 3 frames, low tier only: low Standard 0.5 fps, avg 2053.40 ms, p95 1230.00 ms, worst 3781.90 ms, 324(400) calls; low Clean 0.5 fps, avg 2177.40 ms, p95 2189.90 ms, worst 2302.10 ms, 306(308) calls. Report lines: `Software renderer: YES - NOT A REAL GPU RUN`, `gpu_compositing=disabled_software`, `webgl=unavailable_software`. Shots 1280 x 720, aspect 1.778, luma mean 0.542 (day) / 0.513 (golden) / 0.128 (night); opened and checked: full window, Ocean Drive hotels and beach, not black, not stretched.
- **Needed from Amrit:** unzip v3.5.0 on the Windows PC, Command Prompt in the folder, run `ViceHarbor.exe --benchmark`, wait for the window to close, send `Documents/ViceHarbor-benchmark.txt` (+ `.json`, 12 PNGs). Plain boot check: double-click `ViceHarbor.exe`, no flags.

## JOB B - sky fixes (post untouched; `public/round24.js`)

MAD 640 x 360, lower is better; table `shots/r25_evidence_mad.png`, pictures `shots/r25_evidence_refs.png`.

| variant | change | ref_a | ref_b | ref_c | ref_d | decision |
|---|---|---|---|---|---|---|
| v3.4.0 | shipped Update 25 | 73.46 | 54.04 | 75.57 | 101.26 | baseline |
| d1 | dusk keyframe 18.0 h (old night) | 73.18 | 54.03 | 62.94 | 101.88 | idea wins |
| d5 | dusk darker: zen 0.46,0.42,0.46 / mid 0.58,0.50,0.48 / hor 0.74,0.60,0.50 | - | - | **62.64** | - | KEEP |
| d8 | dusk neutral (0.44,0.43,0.46 / 0.57,0.51,0.49 / 0.73,0.61,0.51) | - | - | 62.81 | - | revert |
| d6 | dusk warm dark (0.42,0.36,0.38 / 0.54,0.44,0.42 / 0.72,0.54,0.44) | - | - | 64.55 | - | revert |
| d7 | dusk cool dark (0.38,0.38,0.44 / 0.48,0.46,0.48 / 0.64,0.56,0.52) | - | - | 65.17 | - | revert |
| d9 | d5 with horizon 0.80,0.64,0.52 | - | - | 64.51 | - | revert |
| d10 | dusk dark purple (0.42,0.41,0.45 / 0.54,0.49,0.48 / 0.70,0.59,0.50) | - | - | 64.80 | - | revert |
| d3 | dusk warm bright (0.64,0.54,0.58 / 0.82,0.66,0.62 / 0.98,0.78,0.64) | - | - | 68.80 | - | revert |
| d2 | dusk bright mauve (0.60,0.56,0.62 / 0.76,0.68,0.66 / 0.92,0.80,0.68) | - | - | 68.40 | - | revert |
| d4 | dusk light grey (0.58,0.56,0.60 / 0.76,0.72,0.71 / 0.94,0.86,0.80) | - | - | 70.24 | - | revert |
| n4 | night R/G 1.64 (zen 0.36,0.20,0.24 / mid 0.42,0.23,0.25 / hor 0.54,0.29,0.28) | - | 54.25 | - | - | revert |
| n6 | night R/G 1.65 (0.40,0.235,0.24 / 0.46,0.265,0.25 / 0.58,0.315,0.27) | - | 54.72 | - | - | revert |
| n1 | night R/G 1.62 (0.40,0.24,0.26 / 0.46,0.27,0.27 / 0.58,0.33,0.30) | - | 54.78 | 64.91 | - | revert |
| n3 | night R/G 1.63 (0.38,0.22,0.30 / 0.44,0.25,0.30 / 0.56,0.31,0.32) | - | 54.96 | - | - | revert |
| n2 | night R/G 1.76 (0.42,0.23,0.28 / 0.48,0.26,0.29 / 0.60,0.32,0.32) | - | 55.22 | - | - | revert |
| n5 | night R/G 1.86, B/G 1.15: zen 0.44,0.23,0.24 / mid 0.50,0.26,0.25 / hor 0.62,0.31,0.27 | - | **55.29** | - | - | KEEP |
| dk0 | dusk keyframe only (d5 targets, old night) | 73.07 | 54.00 | 62.95 | 101.75 | step 1 |
| u26 | **v3.5.0 shipped = d5 + n5 defaults** | **73.08** | **55.24** | **62.95** | **101.76** | SHIPPED |

- Weights (`public/round24.js`): `wD = clamp(1 - |t - 18.0| / 0.7)`; `night *= 1 - wD * 0.85`; `golden *= (1 - night)(1 - wD)`; `day = clamp(1 - max(night, golden, wD))`. At 16.9 h (ref_a) and 12.5 h (ref_d) `wD = 0`: same-run check dk0 vs u26 = 73.07 vs 73.08 and 101.75 vs 101.76. ref_d moves 101.26 -> 101.76 between runs from cloud drift (cloudy weather).
- Sky band, shipped vs reference (luma, sat, R/G, B/G): ref_a 0.426 0.515 0.95 1.04 | 0.564 0.367 0.73 1.10 (unchanged); ref_b 0.160 0.620 1.86 1.15 | 0.230 0.469 1.86 1.16 (R/G 1.19 -> 1.86, B/G 1.15 vs 1.16, sat 0.468 -> 0.620 = +0.151); ref_c 0.344 0.432 0.88 0.95 | 0.496 0.132 1.10 1.01 (sat 0.651 -> 0.432, gap still +0.300; R/G 0.55 -> 0.88; luma 0.462 -> 0.344, gap -0.152); ref_d 0.563 0.503 0.66 1.11 | 0.719 0.249 0.93 1.07 (unchanged).
- Trade-offs: the brighter dusk variants read closer in the band (d2 luma 0.430, sat 0.418, R/G 0.96; d4 luma 0.441) but score MAD 68.40 / 70.24 on ref_c against 62.64 for the darker d5. The night R/G fix to 1.86 costs +1.20 MAD and +0.151 band saturation on ref_b; milder n6 (R/G 1.65, sat 0.581, MAD 54.72) and n4 (R/G 1.64, MAD 54.25) were not kept because the job names R/G 1.86. Band RGB distance on ref_b sky falls from 0.196 to 0.142-0.179 on every night variant.

## Not proved
- Real Windows PC: GPU name, driver version, Windows build, frame times at 4 tiers x 2 qualities, screenshots from that machine. Not measured this round.
- `--benchmark` has not run on a physical GPU (SwiftShader reduced mode only: 1 stop x 3 frames, low tier).
- ref_c band luma -0.152 and band saturation +0.300; ref_b band saturation +0.151; dusk targets tuned on ref_c only; fps from this VM is software GL only.
