# Vice Harbor - Windows Desktop App

Update 28 (v3.7.0), "Close the last reference gaps, and prove the frame rate from a normal launch": the ref_c / ref_d condo conflict is solved by time of day, the day sky and the night sky are matched to the references, the sand highlight was measured (no clipped pixels) and the roll-off trial was reverted, and a plain launch now runs a short background frame rate check once per version and saves it to Documents (ViceHarbor-autoprobe.txt and .json) with one toast. Four-pair MAD (640 x 360): **72.90 / 53.21 / 62.82 / 68.47** (v3.6.0: 73.07 / 54.57 / 62.69 / 70.17).

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,537,641 bytes / 209.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `dfefde44a59a31e32b931a2ba78a5dc0aa8e2247f3addfff08e0a3e149e1251e`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v3.7.0
- **Evidence file (numbered proofs, numbers, pictures in `shots/`):** shots/r27-EVIDENCE.md

## New in Update 28 (v3.7.0) - "Close the last reference gaps, and prove the frame rate from a normal launch"

- **1. Four-pair MAD, one change at a time, winners kept and losers reverted (`shots/r27_mad_card.png`):**

| variant | ref_a | ref_b | ref_c | ref_d | decision |
|---|---|---|---|---|---|
| base: v3.6.0 state, R27 levers neutral | 73.07 | 54.57 | 62.69 | 70.17 | reference row |
| c0 condo 1 (pale tower all times, R26 lever) | 73.07 | 54.85 | 65.67 | 71.42 | REVERT (ref_c +2.98) |
| c1 + condoDay (pale concrete day + night, teal glass in the dusk pass) | 73.08 | 55.27 | 62.53 | 69.14 | KEEP (ref_d -1.03, ref_c -0.16) |
| c2 + daySky v2 (zen .50 .60 .78 / mid .62 .71 .85 / hor .83 .88 .93) | 73.02 | 54.62 | 62.59 | 69.17 | KEEP (ref_d sky sat gap -> -0.003) |
| c3 + nightSky nD (zen .36 .30 .27 / mid .40 .32 .28 / hor .45 .34 .29) | 73.02 | 54.41 | 62.59 | 69.17 | KEEP (ref_b R/G 2.36 -> 1.46) |
| c3n nightSky v2 bright warm (zen .52 .42 .36 / hor .66 .50 .42) | 73.05 | 57.30 | 62.62 | 69.80 | REVERT (ref_b +2.73) |
| c4 + sandRoll (sand roll-off map, ceiling 244) | 73.19 | 54.62 | 62.62 | 71.36 | REVERT (ref_d +1.19) |
| c5 + sandRoll + dayExp 1.06 | 73.12 | 54.62 | 62.54 | 70.22 | REVERT (pavement luma gap -0.066) |
| **SHIP v3.7.0 = c1 + c2 + c3 (clean run of the defaults)** | **72.90** | **53.21** | **62.82** | **68.47** | SHIPPED (-0.17 / -1.36 / +0.13 / -1.70) |

  - ref_b noise +-0.15, day pairs up to +-0.5 between restarts. c1 was measured with the first gate; the shipped rule is `teal = condoByDay && duskW >= 0.5`, re-asserted every tick, and its clean run gives ref_b 53.21 (the pale tower at night helps ref_b; R26 measured the same).
- **2. ref_c / ref_d condo conflict solved by time of day (`public/round26.js` `condoTick` / `setCondo`, `condoDay: 1`):** pale concrete (0xe8e2d6) in daylight and at night; original teal glass tower in the dusk pass (dusk weight 0.5 and above). ref_d far buildings luma gap **-0.093 -> -0.055**, R/G gap **-0.21 -> -0.16**, sat gap +0.061 -> -0.002; ref_c keeps teal glass (62.82).
- **3. ref_d sky (`daySky` v2):** sky band saturation gap **+0.029 -> -0.002** (R26 reported +0.095 with double-gamma numbers), luma gap **-0.090 -> -0.077**.
- **4. Night sky (`nightSky` nD):** the R26 "pink R/G 2.36" came from a harness step that wiped the R26 night override; the real v3.6.0 default was dark navy (sky pixel 8,14,31). New sky pixel **(63,57,52)** vs reference **(67,55,55)**; band sat 0.717 -> **0.490** (ref 0.469), B/G 1.79 -> **1.11** (ref 1.16), R/G 1.63 -> **1.46** (ref 1.86, set by the pink-lit hotel in the band).
- **5. Sand highlight:** no sand pixels are clipped: the R26 number (234,234,235) was a double-gamma error. Raw clear-weather sand is **(211,212,213)**, luma 0.830, **0.0000** pixels at 0.98 or above. The roll-off trial did nothing at the bright end and moved the pavement luma gap from -0.028 to -0.066, so it was reverted (`sandRoll 0`, `dayExp 1`); ref_d pavement luma gap stays **-0.028** (`shots/r27_sand_strip.png`).
- **6. Autoprobe - the frame rate saves itself (`desktop/main.cjs`, `desktop/preload.cjs`, `public/game.js`):** a plain launch (double-click, Click to play) starts a hidden child once per version, 3 s after the title card is up: 3 fixed Ocean Drive views (13.0 / 17.25 / 21.6 h, clear), uncapped, at the GPU-picked tier, about 10 s on a GPU. It writes `Documents\ViceHarbor-autoprobe.txt` and `.json` with GPU name, vendor, driver, Windows build, renderer string, resolution, tier chosen, avg / p95 / worst frame ms and fps per view, draw calls, triangles, and the line `Software renderer: YES - NOT A REAL GPU RUN` or `NO - hardware GPU`. The visible window shows one toast: "Frame rate check saved to Documents" with the file name. The next launch of the same version does nothing. `--benchmark` and `--report` are unchanged. VM run (SwiftShader, software rendering, NOT Amrit's frame rate): tier low, 0.3 / 0.5 / 0.6 fps; logs in `shots/r27_autoprobe/`.
- **7. Budget (same probe, 1280 x 720, frame calls):** low **311** (budget 514), medium **415** (631), high **557** (590), ultra **571** (914); clean standard 539, clean clean 533. All four tiers inside budget.
- **8. Delivered v3.7.0:** zip 219,537,641 bytes, SHA-256 `dfefde44a59a31e32b931a2ba78a5dc0aa8e2247f3addfff08e0a3e149e1251e`; payload hashes equal the local files; live page shows Update 28 / v3.7.0, HEAD length 219,537,641, POST /__upload/init 404, downloaded zip SHA equals the build SHA.
- **Not proven:** Amrit's Windows GPU frame rate (the VM has no GPU: SwiftShader, 0.3-0.6 fps, not a real GPU run); Windows-specific autoprobe paths (Documents path, windowsHide, Windows build string, GPU name/driver); the toast was checked by log lines, not by a screen picture; ref_b band R/G stays 0.40 below the reference because the reference band holds the pink-lit hotel.

## Older updates

Update 27 (v3.6.0) and earlier update notes are in the git history of this file (the commit before this one) and in the evidence files: `shots/r26-EVIDENCE.md` (Update 27), `shots/r25-...`, `shots/r24_...`, `shots/r23-...`, `shots/r22_...`, `shots/v23-EVIDENCE.md`, `shots/v22-EVIDENCE.md`, `shots/v21-EVIDENCE.md`, `shots/v20-EVIDENCE.md`, ...

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional flags: `ViceHarbor.exe --report`, `--debug`, `--benchmark` (same as earlier builds). A plain launch (no flags) runs the automatic frame rate check once per version and saves it to Documents.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.
