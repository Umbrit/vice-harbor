# Update 15 (v2.4.0) — evidence and before/after proofs

**Build:** `ViceHarbor-Windows-x64.zip` — 219,329,561 bytes (209.2 MiB), SHA-256 `ba0b8950716517906d7cd063e276ecf5fcd4df2dd017f765e4069873dfad1081`
**Download page:** https://vice-harbor-75dm0r.freebuff.site/download/ (the zip is not attached to the release; the release links the page)
**Tests:** Linux build VM, Electron 45.8.2, **no GPU** (SwiftShader software OpenGL). Everything below was run there unless it says otherwise.
**Not proven here:** Windows behaviour, a real graphics card, a physical controller, and anything that needs ears (see §9).

Pictures are in `shots/`. Before pictures marked `r14before` were taken with the v2.3.0 web build (files extracted from the v2.3.0 zip) at the same camera positions as the after pictures.

---

## 1. Hardware and performance report (pause menu "Diagnostics" + `ViceHarbor.exe --report`)

**What was added:** a Diagnostics panel in the pause menu and a `--report` command-line flag. Both run the same fixed 30-second route: Downtown street on foot (10 s) → Harbor Bridge driving (10 s) → Vice Beach promenade on foot (10 s). At the end it writes `ViceHarbor-report.json` and `ViceHarbor-report.txt` to the Documents folder and shows the toast **"Report saved to Documents"**.

**Proof (numbers printed by the app in this VM):**
- Panel opens from the pause menu: `r14_diag_panel.png` (GPU, CPU, RAM, screen, window, tier, scale, live draw calls).
- Route running with the progress HUD: `r14_diag_running.png`.
- Finished panel with the report headline and "Saved to Documents": `r14_diag_panel_after.png`.
- Files written by the app (logs `build/logs/r14_diag_final.out`): `build/realism-home/Documents/ViceHarbor-report.txt (2,563 bytes) and build/realism-home/Documents/ViceHarbor-report.json (7,079 bytes), written at 04:35 UTC. The app printed [report] saved ... and the panel/toast showed "Report saved to Documents: Documents/ViceHarbor-report.txt"`
- Headline line as written into the .txt: `Vice Harbor v2.4.0 ran at 1.4 fps average on SwiftShader Device (Subzero) (Google) at Low tier.`
- `Route (panel run, Low tier, software GL): 41 frames over 37.22 s, 1.4 fps average, 1% low 0.9 fps, worst frame 1067.6 ms, 41 of 41 frames under 30 fps, draw calls 213 average / 304 peak, triangles 410,684 average / 695,723 peak, textures 837, geometries 468. Per location: Downtown street on foot 1.1 fps (11 frames, 9.66 s), Harbor Bridge driving 1.3 fps (12 frames, 9.12 s), Vice Beach promenade on foot 1.8 fps (18 frames, 9.9 s)` (samples, average fps, 1% low fps, worst frame ms, frames under 30 fps, draw calls, triangles, textures, geometries; per-location lines; the car was entered and moved: yes. The car moved 8.9 m in 9.12 s and reached 11.8 m/s. It is slow because at 1.3 fps the game clock only advances 0.1 s per frame (clamped); on a real GPU the same 10 s leg covers much more road).
- `--report` flag (real launch of the packaged app with `--report`, log `build/logs/r14_report_cli.out`): ran from the packaged app with `--report` and no menu clicks: headline "Vice Harbor v2.4.0 ran at 1.7 fps average on SwiftShader Device (Subzero) (Google) at Low tier"; 48 frames over 35.71 s, 1% low 0.9 fps, worst frame 1092.7 ms, draw calls 222 average / 326 peak, triangles 425,660 average / 778,128 peak; legs: Downtown street on foot 1.3 fps, Harbor Bridge driving 1.4 fps with the car moved 9.4 m (12.5 m/s at the end), Vice Beach promenade on foot 2.4 fps. It wrote `build/report-cli-home/Documents/ViceHarbor-report.txt` (2,583 bytes) and `ViceHarbor-report.json` (7,099 bytes) by itself. The app stayed open after saving (as a desktop app does); the test closed it when the files were there

**Report contents:** GPU renderer string + vendor (raw WebGL string kept too), driver version when Electron exposes it (on Windows from `app.getGPUInfo`; in this VM WebGL/ANGLE exposes none, and the report says so), CPU model and logical cores, total RAM, screen resolution + scale, window size and render buffer, chosen tier, every graphics setting (resolution scale, draw distance, shadows, motion blur, bloom, AO, FXAA, v-sync, volumes, ped/car/traffic ranges and caps), average fps, 1% low fps, worst frame ms, average/median frame, draw calls (average/peak), triangles (average/peak), textures, geometries, frames under 30 fps, and the plain-English headline at the top.

**Not proven here:** the Windows Documents path and Windows driver string — only Amrit's PC can produce those. On this VM the GPU is reported as `SwiftShader Device (Subzero) (Google)` and flagged as a software renderer.

---

## 2. Cars

**What changed:**
1. **GLB source fix** (`build/research/r14_carfix.py`, originals kept in `build/research/r14_orig_vehicles/`): the diffuse atlas of all 9 car models is normalised where it is paint (HSV + local smoothness + hue gating; paint brightness becomes `V' = Vm + (V−Vm)·k`, k = 0.38/0.42), which removes the dark/bright paint patches on doors and wings; the mirror quads (47–114 triangles per car) are re-pointed to the door-skin paint texel. Files (bytes before → after): sedan-black 318,585→379,821; sedan-blue 367,608→412,201; sedan-beige 343,107→471,895; sedan-luxury 330,956→422,498; supercar 300,438→460,960; sports-black 339,377→333,007; taxi 370,763→480,036; truck 363,601→415,908; police 333,527→407,495. All 9 images decode after the rewrite.
2. **Pickup wheels** (`realism.js`): the `truck` GLB's wheels are shrunk to 82 % and pulled 14 cm inward so they sit under the arches.
3. **Near-detail radius** (`carFull`, metres): Low 4→0.5, Medium 16→5, High 13→7, Ultra 18→9. The door/bonnet cut-out meshes looked jagged (torn bumper edges, loose wheels) within the old radius; parked and traffic cars now draw the smooth merged shell unless they are very close. The player's own car still uses the openable-panel mesh.

**Before / after (same cars, day and night):**

| Car | Before (day) | After (day) | Before (night) | After (night) |
|---|---|---|---|---|
| Washington (sedan-black) | `r14_r14before_car_washington_front.png` | `r14_after_close_washington_day.png` | `r14_r14before_car_washington_night.png` | `r14_after_close_washington_night.png` |
| Oceanic (sedan-blue) | `r14_r14before_car_oceanic_front.png` | `r14_after_close_oceanic_day.png` | `r14_r14before_car_oceanic_night.png` | (not re-shot at night; see `r14_r14before_car_oceanic_night.png` before) |
| Comet (supercar) | `r14_r14before_car_comet_front.png` | `r14_after_close_comet_day.png` | `r14_r14before_car_comet_night.png` | `r14_after_close_comet_night.png` |
| Banshee (sports-black) | `r14_r14before_car_banshee_front.png` | `r14_after_close_banshee_day.png` | `r14_r14before_car_banshee_night.png` | `r14_after_close_banshee_night.png` |
| Pounder (truck / pickup) | `r14_r14before_car_pounder_front.png` | `r14_after_close_pounder_day.png` | `r14_r14before_car_pounder_night.png` | `r14_after_close_pounder_night.png` |
| Burrito (custom van) | `r14_r14before_car_burrito_front.png` | `r14_after_close_burrito_day.png` | `r14_r14before_car_burrito_night.png` | — |
| Premier (sedan-beige) | `r14_r14before_car_premier_front.png` | `r14_after_close_premier_day.png` | — | — |

![Banshee before](r14_r14before_car_banshee_front.png)
![Banshee after](r14_after_close_banshee_day.png)
![Comet before](r14_r14before_car_comet_front.png)
![Comet after](r14_after_close_comet_day.png)
![Pounder before](r14_r14before_car_pounder_front.png)
![Pounder after](r14_after_close_pounder_day.png)
![Comet night before](r14_r14before_car_comet_night.png)
![Comet night after](r14_after_close_comet_night.png)

**Also measured:** the pickup after the wheel fix, day and night (`r14_after_close_pounder_day.png`, `r14_after_close_pounder_night.png`); 7-car row in day and night (`r14_r14after_car_*_front.png`, `r14_r14after_car_*_night.png` - an intermediate run from the same day with the same GLB files, before the flat-box kit was removed).

**Still not done / honest limits:** the bodies are the same GLB meshes (no new bevelled geometry was authored — the improvement is the paint atlas fix, the mirror UV fix, the truck wheel fix and the smooth-shell LOD); a small dark quad still floats on the bonnet of several GLB sedans (an atlas stray quad that was already there in v2.3.0 — see `r14_after_close_washington_day.png`); the custom box-built vans and buses (`burrito`, `benson`, buses) were not rebuilt and still look blocky (`r14_after_close_burrito_day.png`). A flat-box "detail kit" (plates, shut lines) was built and tested this round and removed again because it did not fit the sculpted bodies (`r14_kit_on_banshee.png` shows it).

---

## 3. Night lighting

**What changed:** stronger street-lamp glow (emissive 0.12+2.8·n → 0.12+3.4·n), bigger and brighter light pools (radius 9.5→11.5 m, opacity 0.28·n → 0.52·n), a new warm light-spill layer on the pavement in front of every shop window plus coloured neon streaks on the road (one instanced mesh, 1 draw call), car headlights spot 5→7 intensity, 55→62 m range, 0.55→0.62 rad cone, and visible headlight beams (2 additive wedges + a road pool, 2 draw calls, only while driving at night).

**Proof shots (three places, before/after):**

| Place | Before (v2.3.0) | After (v2.4.0) |
|---|---|---|
| 1. Downtown street | `r14_r14before_night_1_downtown.png` | `r14_after_night_1_downtown.png` |
| 2. Southside shop corner | `r14_r14before_night_2_southside.png` | `r14_after_night_2_southside.png` |
| 3. Storefront row (Vice Beach edge) | `r14_r14before_storefronts_night.png` | `r14_after_storefronts_night.png` |
| Vice Beach promenade | — | `r14_after_night_3_beach.png` |
| High tier, walking (same street) | — | `r14_high_walk_night.png` |
| High tier, driving | — | `r14_high_drive_night.png` |

![Southside night before](r14_r14before_night_2_southside.png)
![Southside night after](r14_after_night_2_southside.png)
![Downtown night before](r14_r14before_night_1_downtown.png)
![Downtown night after](r14_after_night_1_downtown.png)

**Headlight beams:** `r14_after_beams_night.png` (camera ahead on the road) and `r14_after_beams_night_side.png` (3/4 front: two cones on the tarmac). HUD in that frame at Low: 174 draw calls, 340k triangles.

**Cost (measured, benchmark table in §8):** Low-tier benchmark: outside draw calls average 209 → 217, peak 318 → 318; average triangles 351,986 → 401,166; interiors worst 75 → 75. The street-life kit costs 1 draw call and 26,376 triangles; the night spill layer costs 1 draw call (it is in the scene at day too, opacity 0 at noon); the headlight beam mesh costs 2 draw calls and only while driving at night.

---

## 4. Glass and facades

**What changed:**
- **Storefronts rebuilt** (1024×256 texture, 4 bays: CAFE, MARKET, PHARMACY, RECORDS): dark tinted glass, a visible interior behind the glass (shelves, counter, ceiling strip, pendant lamps, vignette), a separate emissive lit-room map, roughness 0.24, metalness 0.32, envMapIntensity 0.6. PHARMACY's room is dim and cool (glow 0.34) — no more bright pale-blue slab. UVs now cover a whole number of 4 m shop bays, so no sign is cut in half.
- **Windows are not all the same brightness:** lit chance raised (glassA 0.40→0.46, glassB 0.34→0.40, glassC 0.30→0.38, towerStone 0.30→0.42, officeA 0.32→0.44, officeB 0.34→0.44); lit alpha range widened 0.22–0.60 → 0.10–0.72; glass-wall brightness range 0.30–0.70 → 0.12–0.74; some cool windows are now teal or blue instead of all warm; facade emissive 1.15→1.05; storefront emissive clamp 0.66→0.56.
- **Skyline:** Low tier no longer culls the building/storefront meshes while the merged roofs stay visible. `round7.js` draws the merged skyline at every tier and the old per-chunk cull loop is gone; the skyline does not cast shadows on Low (saves about 17 shadow-pass draw calls).

**Before / after:**
- Day storefronts: `r14_r14before_storefronts_day.png` vs `r14_after_storefronts_day.png`.
- Night storefronts: `r14_r14before_storefronts_night.png` vs `r14_after_storefronts_night.png`; Downtown pair in §3.
- Shop row close-up: `r14_after_storefronts_day.png` (day) and the `r14_after_street_props_day.png` (day, with sign text intact).
- Skyline (Low tier, same camera): `r14_r14before_skyline_day.png` (floating roofs, no buildings) vs `r14_after_skyline_day.png` (complete city); night pair `r14_r14before_skyline_night.png` vs `r14_after_skyline_night.png`.
- Facade variety: `r14_after_facade_day.png`, `r14_after_peds_lineup.png` (towers behind), `r14_high_drive_night.png`.

![Skyline Low before](r14_r14before_skyline_day.png)
![Skyline Low after](r14_after_skyline_day.png)
![Storefronts night before](r14_r14before_storefronts_night.png)
![Storefronts night after](r14_after_storefronts_night.png)

---

## 5. Crowd and street life

**Peds:** height 0.90–1.07 → 0.86–1.13 (wider range), shoulder/hip build 0.90–1.10 → 0.82–1.22, body depth 0.93–1.03 → 0.86–1.12, and each ped gets its own walk cadence (`gait` 0.80–1.26) that scales the walk clip speed. Measured on the 10-ped lineup (`pedLook()` in `build/logs/r14_final.out`): heights 0.91–1.08 (tallest is 19 % taller than the shortest), builds 0.85–1.16, 10 different tops in 10 peds. Clothes palettes, hats, hair, beards and glasses come from `life.js` (unchanged this round).
Before/after lineup: `r14_r14before_peds_lineup.png` vs `r14_after_peds_lineup.png`.

**Street props:** new prop kit with 12 kinds — bin, bench, hydrant, cone, road sign, striped awning, street-food cart (10 of them), news box, planter, bollard, mailbox, bus-stop bench — merged into **one** mesh: **281 instances, 26,376 triangles, 1 draw call** (`window.__r14StreetLife`, log line `[r14] street life` in `build/logs/r14_after_life.out`). Sidewalk props sit about every 9.5 m per pavement (never inside a junction, 4.6 m minimum spacing), 42 awnings on shop fronts.
Before/after: `r14_r14before_street_props_day.png` vs `r14_after_street_props_day.png`, `r14_after_street_props_day2.png`, and the night shots in §3 (Southside shows carts, hydrant, bins, awnings, benches, peds).

![Peds before](r14_r14before_peds_lineup.png)
![Peds after](r14_after_peds_lineup.png)
![Street before](r14_r14before_street_props_day.png)
![Street after](r14_after_street_props_day.png)

**Limits:** peds are still low-poly figures (blocky shoulders, no fingers); the three "near" body types and clothes are palette swaps of the same rig. "No 30 m stretch looks empty" is met on the city pavements by the prop spacing above; it is not proven for the hills/rural roads (the kit only covers the city grid).

---

## 6. High tier playthrough — what really happened

The High preset was started on the same VM (software OpenGL, no GPU). Result: **the VM cannot carry High tier.**
- High preset active: scale 1.00×, car range 68 m, pedestrian range 56 m, traffic cap 11 (`build/logs/r15_high.out`).
- Walking on the Downtown street at night: **0.28 fps** (6 frames in 21.6 s); HUD 0.2–0.3 FPS, 356 draw calls, 899–942k triangles (`r14_high_walk_night.png`).
- Driving the same street: **0.61 fps** (17 frames in 27.8 s); HUD 0.4 FPS, 257 draw calls, 577k triangles; the car reached 9.5 m/s (43 km/h) (`r14_high_drive_night.png`).
- A full story playthrough at High tier was **not** done; the session was stopped after these two measurements. The High-tier benchmark row exists (§8) and frame rates there are 0.4–0.5 fps.

---

## 7. Audio (levels and triggers)

**New: the player's own engine had no sound loop at all** (v2.3.0 only had tyre hum, wind and the nearest traffic car). Now there is an engine loop (saw + square + sub triangle through a lowpass, plus an intake noise layer) with 4 gear steps; pitch and gain follow speed and throttle (`sound.js` + `throttle`/`carMax` in the game's mixer state).
**Measured in game** (`build/logs/r14_final.out`, `audioInfo()`):
- idle: gain **0.026**, 66.8 Hz
- throttle held, 3.28 m/s: gain **0.059**, 129.4 Hz (tyre hum 0.000 → 0.118)
- moving, 6.19 m/s: gain **0.061**, 140.8 Hz

**Distance falloff:** `1/(1+0.075·d)` → `1/(1+0.085·d+0.0042·d²)`: at 30 m 0.308 → 0.135 (−10 dB → −17 dB), at 80 m 0.143 → 0.030 (−17 dB → −30 dB), at 150 m 0.082 → 0.011. All one-shots that use `falloff()` (gunshots, horns, boot, door, etc.) get this.
**Footstep surfaces:** the surface picker now also returns `grass` in city park lots and `wood` on the beach boardwalk; the set is pavement, tile, sand, grass, water, wood.
**Not changed:** music bed, DJ voice, radio stations, siren/police-boat/crowd/tyre loops (levels unchanged).

**Cannot be judged without ears:** whether the new engine actually sounds like an engine, its mix against tyres/wind/radio, footstep loudness on each surface, siren and gunshot loudness after the new falloff, speech/DJ clarity, clipping or muddiness. No listening test was done; the numbers above are gains and frequencies read from the Web Audio graph, and they only came from the headless test run (the audio context reports `running` in the harness).

---

## 8. Performance benchmark (cost of the visual pass)

`ViceHarbor-benchmark.json` from `--benchmark` on the same VM (6 outside stops + 20 interiors, every tier), v2.3.0 vs v2.4.0:

| Tier | Draw calls avg (v2.3.0 → v2.4.0) | Draw calls max/peak (v2.3.0 → v2.4.0) | Triangles avg (v2.3.0 → v2.4.0) | Interiors worst calls (v2.3.0 → v2.4.0) | fps in this VM (v2.4.0) |
|---|---|---|---|---|---|
| Low | 209 → 217 | 318 → 318 | 351,986 → 401,166 | 75 (Int. Club Neon) → 75 (Int. Club Neon) | 1.2 |
| Medium | 292 → 286 | 501 → 428 | 454,121 → 560,532 | 89 (Int. Club Neon) → 89 (Int. Club Neon) | 0.8 |
| High | 337 → 348 | 504 → 513 | 643,892 → 766,196 | 93 (Int. Club Neon) → 93 (Int. Club Neon) | 0.4 |
| Ultra | 415 → 399 | 624 → 555 | 854,648 → 965,702 | 93 (Int. Club Neon) → 93 (Int. Club Neon) | 0.4 |

Low outside worst is the number the release notes quote. The delta comes from the merged skyline at Low (+17 draw calls, no shadow casting), the night spill mesh (+1), the street-life mesh (+1), and the halved near-detail radius (fewer cars in cut-out mode). Frame rates in this VM are software-rendering numbers only.

---

## 9. What is still not proven, and what Amrit must do

**Not proven here:**
1. Windows: the `.exe` was not run on Windows (no Windows or Wine on the build VM). The zip payload was built and run with Linux Electron only.
2. A real GPU: every number here is SwiftShader software rendering. Real fps, real driver string and real frame times need Amrit's PC.
3. A physical controller: no gamepad was connected (unchanged from earlier rounds).
4. Sound by ear: see §7.
5. High-tier playthrough: not carried by this VM (§6).
6. Cars: body shapes are unchanged (atlas/UV/wheels/LOD fixes only); the custom box vans/buses are still blocky; a small stray dark quad remains on some GLB bonnets; the flat-box detail kit was removed.

**What Amrit must do:**
1. Unzip `ViceHarbor-Windows-x64.zip`, run `ViceHarbor.exe`.
2. Open the pause menu (Esc) → **Diagnostics & hardware report** → start the 30-second test (or run `ViceHarbor.exe --report` from the unzipped folder).
3. Wait for the toast "Report saved to Documents".
4. Send back **`ViceHarbor-report.txt`** from `Documents` (and `ViceHarbor-report.json` if easy). The .txt is the readable one; the .json has the same numbers.
5. Optional: look at the car close-ups and the night streets and say if the look is right on a real screen.
