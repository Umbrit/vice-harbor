# Update 19 (v2.8.0) — "Reference match": evidence

Numbers below come from `build/logs/r18_match.out`, `r18_match2.out`, `r18_final.out`, `r18_probe17.out`; pictures are `shots/ref_a.png`, `ref_b.png`, `beach_*.png`, `r18_*.jpg/png` (the comparison sheets are `.jpg`, the raw captures are 1280x720 PNG; the pictures are kept in the local `shots/` folder, not committed). Every harness run ended with `errs []` and `errors=0 exceptions=0`.

## 0. Build, live file, method

- Zip `ViceHarbor-Windows-x64.zip`: **219,444,137 bytes (209.3 MiB)**, SHA-256 `dfebc3a748c2dfce416c0d712c782da9b89b1aff4280413a0d8a3ee714bf89c0` (Electron 45.8.2, Windows x64).
- Live page https://vice-harbor-75dm0r.freebuff.site/download/ shows `Update 19 · v2.8.0`, `219,444,137 bytes (209.3 MiB)`, the same SHA-256 and the Update 19 highlights. The live zip was downloaded again, hashed and removed: 219,444,137 bytes, sha256 `dfebc3a7…89c0` — same as the local build; it holds `resources/app/web/round18.js` (71,889 bytes). Live `/round18.js` answers 200 (71,889 bytes). The temporary upload relay is gone (`POST /__upload/init` → 404; `worker.js` has 0 `__upload`).
- Code: new `public/round18.js` (`createRound18`), wired in `public/game.js` (tick, `__game.r18`, `__game.r18State`, grade in `applyGfx`, beach ranges), grade pass and light/sky edits in `public/realism.js`, grade row in `public/ui.js` (`GFX_DEFAULTS.grade = 'on'`), `round18.js` added to `tools/build-desktop.cjs` and `build/research/sync_web.sh`. `public/index.html` was not edited. `APP_VERSION = '2.8.0'`.
- Method: packaged Electron payload (Linux x64 build of the same app files packed into the Windows zip), run in Xvfb with software GL: `node tools/r3.cjs build/research/sc_r18_match.cjs high 1`, one Electron at a time, quality tier **high**, render at pixel ratio 1, 1280x720. `refShot` hides the HUD, sets weather / time / tier / grade, sets a fixed photo camera (position, target, FOV), resets the 36 fixed strip actors, freezes the base city pedestrians, renders 4 frames, reads the canvas and saves a PNG through the desktop bridge to Documents (harness HOME → `build/realism-home/Documents`).
- **References used:** the two GTA 6 reference images attached to the request did not arrive in the workspace (what arrived was a forum comment and a profile page). The references used are two official Rockstar Games GTA VI screenshots: **Vice_City_24.jpg** ("Ref A": golden-hour palm plaza, pink muscle car, woman on the hood, crowd, glass condos) and **Vice_City_06.jpg** ("Ref B": night neon strip, pink OCEAN VIEW neon sign, DIXON blade, police car rear with red tail lights, wet pink road, crowd). Copies: `shots/r18_ref_a.jpg`, `shots/r18_ref_b.jpg`. If the intended screenshots are different, the presets can be re-aimed.

## 1. Reference match mode (proof)

1. **Six presets** (`__game.r18.presets()`):

| preset | camera (x, y, z) | yaw / pitch | fov | time | weather | tier | grade |
|---|---|---|---|---|---|---|---|
| `ref_a` | 200.45, 1.15, 60.7 | 0.588 / 0.0508 | 54 | 16.9 | clear | high | on |
| `ref_b` | 201.35, 1.30, 72.4 | 0.517 / 0.1439 | 50 | 21.4 | clear | high | on |
| `beach_day` | 216.6, 4.2, 108.0 | 0.1818 / −0.0239 | 58 | 12.5 | clear | high | on |
| `beach_sunset` | same camera | same | 58 | 17.35 | clear | high | on |
| `beach_night` | same camera | same | 58 | 21.5 | clear | high | on |
| `beach_guard` | 216.2, 2.45, 45.2 | −0.6023 / 0.0257 | 44 | 15.3 | clear | high | on |

2. **Same shot twice, same framing** (`r18_final.out`): `refShot('ref_b')` called twice in one run. Both results: camera 201.35, 1.30, 72.4 · yaw 0.517 · pitch 0.1439 · fov 50 · time 21.4 · clear · high · grade true · night 1 · dusk 0 · sunDir [0.35, 0.79, −0.51]. `proof_run1.png` vs `proof_run2.png` (both 1280x720): **mean absolute pixel difference 1.63 of 255**, max 229, 12,643 of 921,600 pixels differ by more than 8 (1.4 %) — the film grain seed and moving base traffic. Against the earlier run's `ref_b.png`: mean 1.72, 15,650 pixels > 8 (1.7 %).
3. **Output files:** every shot is a 1280x720 RGBA PNG saved to Documents; bytes: `ref_a` 1,851,226 · `ref_b` 1,796,861 · `beach_day` 2,091,242 · `beach_sunset` 2,073,239 · `beach_night` 1,758,897 · `beach_guard` 2,025,553. Wall time per shot at high tier on software GL: 15.1–23.1 s.
4. **What is frozen and what is not:** the strip content (hotels, palms, 36 actors, parked cars, moving cars, police lights) is seed-fixed and reset before each shot; base city pedestrians are frozen at their current positions; base city traffic keeps moving. Because the base crowd is not reset, the number of city pedestrians in view varies between runs (Ref A: 21–26; Ref B: 1–10) while the strip count is fixed (12 at Ref A, 21 at Ref B).

## 2. Side-by-side against the GTA 6 reference

**Ref A — golden-hour street.** `shots/r18_compare_a.jpg` (reference left, build right).

Build numbers (`r18_match.out`, `ref_a`): time 16.9, clear, dusk 0.128, night 0, sunDir [−0.71, 0.29, 0.64] (low sun from the west-south-west, behind the hotel row, so the facade is in soft sky-lit shade and the road and east sidewalk catch the sun), 1280x720, 5 cars in view (2 parked), 38 pedestrians in view (26 city + 12 strip). What matches: pink OCEAN VIEW sign and wall at the left, glass lobby and doorway, crowd on the sidewalk, a low white supercar facing the camera on the west kerb, a yellow taxi behind it, CORAL SANDS next door, condo towers behind the roofline, palm crowns overhead, double yellow centre line, road and far palm row at right.

**Ref B — night neon strip.** `shots/r18_compare_b.jpg` (reference left, build right).

Build numbers (`r18_match2.out`, `ref_b`): time 21.4, clear, night 1, dusk 0, sunDir [0.35, 0.79, −0.51], 6 cars in view (3 parked), 22 pedestrians in view (1 city + 21 strip). What matches: big pink OCEAN VIEW neon sign on the facade, pink lit wall, warm lobby glow, uniformed crowd silhouettes on the sidewalk, parked police car seen from the rear with red tail lights and a red light pool on the wet road, pink/red wet-road streaks leading to the camera, CORAL SANDS and DIXON and the glass condos receding north, palm silhouettes, dark navy sky with sparse stars, bright sea horizon at the end of the street.

## 3. The five gaps fixed this round

| ask | what changed |
|---|---|
| 1. Street scale and density | Replaced the single-hotel frontage with a 167 m strip (z −15 → 152): 6 hotels with different heights/colours, canopy, horizontal sign, blade sign, roof sign; 4 condo towers behind; 24 instanced palms; 5 west lamps (z 14, 40, 84, 108, 132; none in front of the OCEAN VIEW sign) and 6 east lamps (x 212.75, z −2 → 128 step 26); planters, bins, benches, cafe tables and chairs (z 21.5–30.5 and 49.5–70), parking meters, utility poles with overhead wires; parking lanes, lane ticks, double yellow centre line, 2 zebra crossings, gutter grime. |
| 2. Light | Golden-hour rig: sun intensity `(0.55 + sqrt(sunY) * 2.45)` with a low-sun mix ramp, warmer hemisphere, cream horizon mixed into the sky, deeper upper-sky blue, fewer stars at night; long soft shadows from the west at 16.9 h. Night rig: pink neon point light at OCEAN VIEW, teal at DIXON (half strength), warm lobby emissive, wet-road streaks. |
| 3. Teal-orange colour grade + toggle | New ShaderPass after `output` (teal shadows, warm highlights, gentle contrast) with a **"Colour grade (teal-orange film look)"** On / Off row in the Graphics menu, default on, saved with the other graphics settings. |
| 4. Crowd and traffic counts at the reference angle | 36 fixed actors (6 sunbathers, 8 promenade walkers, 6 cafe standers, 6 at the hero car, 5 at the police car, 2 at the sea wall, 3 golden-hour extras; the lifeguard guard is separate) and 25 parked + 6 moving vehicles on the strip. In view: Ref A 38 people / 5 cars; Ref B 22 people / 6 cars; beach_day 33 / 8. |
| 5. Materials on the nearest surfaces | Canvas textures: soft-crack asphalt, paver slabs, kerb stone, palm trunk rings, frond, mullioned window glass, warm lobby interior with mullions. Flat ground paint quads (they were vertical planes before), matte stucco walls (roughness 0.96), teal skirting, glass with environment reflection, lobby with day/night emissive. |

Before → after pictures (before = the first Ocean Drive pass inside this round at 12:50, not v2.7.0: v2.7.0 had no camera at this spot): `shots/r18_fix_a.jpg`, `shots/r18_fix_b.jpg`.

## 4. Colour grade toggle (proof)

`shots/r18_grade_b.jpg`: grade ON (default) vs grade OFF, same `ref_b` preset, same frame. `shots/r18_grade_a.jpg`: same for `ref_a`.

- Measured effect of the grade (same frame, on vs off): mean absolute pixel difference **9.94 of 255** on Ref B and **11.83 of 255** on Ref A.
- Graphics menu: `shots/r18_gfx_menu.png` shows the row **"Colour grade (teal-orange film look)"** with On / Off.
- Toggle through the real control (`r18_final.out`): select `gfxGrade` → `off` + change event → select shows `off`, `__game.r18.grade()` → `false`, saved `vice_gfx_v2.grade` → `'off'`; select → `on` → `__game.r18.grade()` → `true`.

## 5. Vice Beach frontage rebuilt: day, sunset, night from one camera

One camera (216.6, 4.2, 108.0 → 203.0, 2.4, 34.0, fov 58), three times: `shots/r18_beach_3up.jpg`.

- `beach_day` 12:30: 33 in view (2 city + 31 strip), 8 cars; blue sky, pale clouds, teal DIXON with vertical blade sign, pink OCEAN VIEW, lamps, overhead wires, parked cars (blue sedan, white supercar, van), zebra crossing, double yellow line, sand with umbrellas, towels and sunbathers, lifeguard tower, sea.
- `beach_sunset` 17:21: dusk 0.487, sunDir [−0.74, 0.17, 0.65]; cream-peach horizon, lavender upper sky, warm light on sand and pavement; 33 in view, 8 cars.
- `beach_night` 21:30: night 1, sunDir [0.33, 0.80, −0.50]; pink and teal neon, lit lobby, glowing lamp globes, dark beach with umbrellas and towels, star field and lit sea horizon; 31 in view (0 + 31), 8 cars.
- Guard: `shots/beach_guard.png` (15:18), `shots/r18_guard.jpg`: lifeguard tower at (222.6, 36) with the rails, roof and sign, a red-shirt guard leaning at the rail (bored), sunbathers under purple, red and teal umbrellas, promenade, hotels behind, sea at right. 5 in view (2 + 3), 0 cars.
- Beach contents added: 4 umbrellas (deterministic positions in x 215.5–237), extra towels, 6 sunbathers, volleyball net at (227.5, 47), 2 sea-wall actors; base beach palms are skipped inside the strip (x < 215.5, z −20…156) so the R18 palm row is the only one there.

## 6. Night dressing values

- Neon point lights (30 m range, decay 2, 0 on low tier): pink `0xff3f9e` at (195.4, 4.6, 62.0) intensity 46 × night; teal `0x2ff5cf` at (195.4, 4.6, 88.0) intensity 46 × 0.5 × night (halved after the first night shot showed the DIXON wall too green).
- Lobby emissive: 0.04 by day → 0.95 at night (lowered from 1.30 so the windows do not blow out).
- Wet-road streaks (additive planes on the road, opacity scaled by night): pink at (198.7, 62) 2.2 × 30 m op 0.34, (201.4, 61) op 0.34, (204.4, 62.5), red pool at (199.6, 68.6) 3 × 9 m op 0.42 with (200.9, 68.2), teal at (199.0, 94.5) and (202.6, 94.5), soft streaks for the other hotels, and a red tail streak attached to the police car (local z −L/2 − 2.4, 2.3 × 5.4 m, op 0.80).
- Police car: parked at z 66.5 on the west kerb, tail sprites, brake material, light bar and tail lights flashing (2.6 Hz, frozen during a shot).

## 7. The five biggest remaining gaps (plain words, with pictures)

1. **People.** The reference has posed, individually dressed people with faces, hair and weight shift (a woman sitting on the bonnet taking a selfie, people leaning and talking). The build has upright mannequin figures with basic faces; no sit-on-car pose, no selfie pose, stiff hands. Picture: `shots/r18_gap1_people.jpg`.
2. **Cars.** The reference cars have real body shapes, chrome trim, custom paint and clear reflections. The build cars are low-poly GLB models with noisy paint; the hero car is a plain white wedge without badges, grille detail or a coloured wrap. Picture: `shots/r18_gap2_cars.jpg`.
3. **Ground and light detail.** The reference street is cobbled with soft long shadows and colour bounce. The build road and pavement are flat textures with hard-edged sun shadows and little bounce; paving slabs are large and uniform. Picture: `shots/r18_gap3_ground.jpg`.
4. **Sky, towers and distance.** The reference has a deep saturated sky, layered clouds and detailed glass towers. The build sky is a paler gradient and the condo towers are flat boxes with a repeating window texture. Picture: `shots/r18_gap4_sky.jpg`.
5. **Night neon and facade detail.** The reference has neon tubes bent along the building, a real blade sign, window frames, balconies and interior detail. The build uses one flat emissive sign panel per hotel, simple window grids and plain wall surfaces. Picture: `shots/r18_gap5_neon.jpg`.

## 8. Known artifacts, staged items, not proven

- **Staged / fixed content:** the strip (hotels, condos, palms, 36 actors, parked and moving cars) is seed-fixed; actors are reset to fixed spots before every shot; base city pedestrians are frozen during a shot; base city traffic keeps moving; the HUD is hidden by the shot tool.
- **Unexplained artifact:** in `ref_a` and `ref_b` a faint blocky horizontal band (about 60 px tall, low-contrast grey) crosses the OCEAN VIEW ground-floor wall and lobby at around 1–2 m height. It survives hiding the lobby, glass, trim, marquees, wet streaks, skirt, roofs and roof sign, and survives grade on/off; it disappears when the whole strip is hidden; lowering wall environment reflection (0.10 → 0.015) and roughness (0.95 → 0.96) made it weaker but did not remove it. Cause not found in this round.
- **Not proven:** behaviour of the zip on Windows (built, hashed and byte-verified live, but not run on a Windows machine here), a real GPU holding 60 fps (all shots here are software GL at high tier, about 0.5–1 fps), a physical controller, and sound by ear. Auto-quality, benchmark mode, gamepad and sound were not touched in this round.
- **Not re-verified in this round:** the earlier Updates 13–18 features (heists, driving, police, story) — no code of theirs was changed except the shared light/sky/grade code in `realism.js`.

## 9. Files touched

- New: `public/round18.js`; harness scenarios `build/research/sc_r18_match.cjs`, `sc_r18_final.cjs`, `sc_r18_probe*.cjs`; image builder `build/research/mk_r18_evidence.py`.
- Changed: `public/game.js`, `public/realism.js`, `public/ui.js`, `public/download/index.html`, `tools/build-desktop.cjs`, `build/research/sync_web.sh`, `README.md`.
- Shots: `shots/ref_a.png`, `ref_b.png`, `proof_run1.png`, `proof_run2.png`, `ref_a_nograde.png`, `ref_b_nograde.png`, `beach_day.png`, `beach_sunset.png`, `beach_night.png`, `beach_guard.png`, `r18_gfx_menu.png`, `r18_compare_a.jpg`, `r18_compare_b.jpg`, `r18_fix_a.jpg`, `r18_fix_b.jpg`, `r18_grade_a.jpg`, `r18_grade_b.jpg`, `r18_beach_3up.jpg`, `r18_guard.jpg`, `r18_gap1_people.jpg` … `r18_gap5_neon.jpg`, `r18_ref_a.jpg`, `r18_ref_b.jpg`.
