# Update 20 (v2.9.0) — "Street-level fidelity": evidence

Every number below was printed by the packaged build (`build/out/ViceHarbor-Windows-x64.zip`, payload run in Xvfb with software GL) or measured on the PNG files that build saved. Logs: `build/logs/r19_m.out`, `r19_n.out`, `r19_stats.out`, `r19_probe2.out` (v2.8.0 baseline), `r19_probe2_after.out`, `r19_pf.out`, `r19_pb.out`, `r19_cars3.out`, `r19_face3.out`, `r19_fg.out`, `r19_shots2.out`. Raw captures are `shots/r19/*.png` (1280x720); sheets are `shots/r19_*.jpg` (in the local project; only this text file is in the Git repo).

## 0. Build, live file, method

- Zip `ViceHarbor-Windows-x64.zip`: **219,463,588 bytes (209.3 MiB)**, SHA-256 `376d7ff67054872b1c881239473c04920cd6cd73eac6b78d820543c440e57deb` (Electron 45.8.2, Windows x64). The zip holds `ViceHarbor-Windows-x64/resources/app/web/round19.js` and `game.js` with `APP_VERSION = '2.9.0'`.
- Live page https://vice-harbor-75dm0r.freebuff.site/download/ shows `Update 20 · v2.9.0`, `219,463,588 bytes (209.3 MiB)`, the same SHA-256 and the Update 20 highlights. The live zip was downloaded again, hashed and removed: 219,463,588 bytes, SHA-256 `376d7ff6…e57deb` (same). The temporary upload relay returned 404 on `/__upload/init` and `/__upload/part` after the production worker was restored.
- Code: new `public/round19.js` (`createRound19`), wired in `public/game.js` (tick, `__game.r19`, `APP_VERSION`), the AO fix in `game.js` (`aoKeep`), and `public/round10.js` cut back to the v2.8.0 SSR path plus one `r7-sky` exclusion. `public/index.html` was not edited.
- Method: `node tools/r3.cjs build/research/sc_*.cjs high 1`, one Electron at a time, quality tier **high** unless stated. Software GL: boot about 20 s, one saved frame about 18 s.
- Same presets as v2.8.0 (`__game.r18.presets()`): `ref_a`, `ref_b`, `beach_day`, `beach_sunset`, `beach_night`; same camera, time, weather, tier and grade.

## 1. Band bug on the OCEAN VIEW wall: cause found and fixed

**Cause: the GTAO (ambient-occlusion) pass, not the wet-road reflections.** The AO depth buffer skipped the R18 hotel/road/paving meshes, so the AO pass saw the far city through the hotel wall and painted the far skyline as a dark band on the wall. `public/round10.js` (SSR) was cut back to the v2.8.0 path; the wall did not change. `public/game.js` `aoKeep` now keeps the hotel, condo, plaza, walk, road, kerb, tower, sign, blade, lamp, cable, chair and metal-furniture meshes in the AO buffer, drops the emissive `neon-`, `wallwash`, `sign-halo` and `blade-halo` meshes, and adds any top-level object within 17 m of the camera so close people and cars get their own AO.

Proof, pass isolation on the same wall patch (`r19_m.out`, `r19_n.out`; numbers are mean and standard deviation of the patch pixels, 0–255):

| probe | wall patch std |
|---|---|
| v2.9.0 build before the fix | 23.88 |
| same, wet-road reflections forced off | 23.88 (no change) |
| same, GTAO pass switched off | **1.6** (ghost gone; mean 101.6) |
| same, bloom pass switched off | 23.87 (no change) |
| after the `aoKeep` fix | **2.52** (mean 99.8) |

`shots/r19_band_bug.jpg`: same crop of the same frame, v2.8.0 (skyline ghost on the wall) against v2.9.0 (clean wall).

![Band bug before and after](r19_band_bug.jpg)

## 2. People

Close body, old rig and impostor: an actor within the close range gets the new close body; between close and rig range it gets the old rig; further out a flat impostor. Triangle counts printed by `__game.r19.closeSample()` (`r19_stats.out`):

| model | close body | rig | impostor |
|---|---|---|---|
| casual-man | 5,936 | 13,816 | 1,580 |
| casual-woman | 5,616 | 13,372 | 1,580 |
| business-man | 5,936 | 13,648 | 1,580 |
| business-woman | 5,616 | 14,880 | 1,580 |
| runner-woman | 5,616 | 13,944 | 1,580 |
| construction-worker | 5,936 | — | 1,580 |

LOD ranges (`__game.r19.lod()`): low close 7 m / rig 0 m (impostor after 7 m), medium 10 / 17 m, **high 15 / 26 m**, ultra 15 / 30 m. **Deviation from the asked 15–40 m:** the rig band ends at 26 m on high and 30 m on ultra, not 40 m. A rig at 40 m on every city pedestrian costs too much for the tier budget.

What the close body has: shoulders, elbows, knees, hands with fingers, hair clumps, clothing folds; and the face kit (eyes, brows, nose, lips, ears, blush, glasses, sunglasses) now attaches to strip actors — before the fix the face kit was silently skipped on these actors.

Six different people, front and back (`shots/r19_peds_sheet.jpg`, 1.55 m from the camera, fov 36, head to knees). Five are strip actors (`business-man`, `casual-woman`, `casual-man`, `business-woman`, `runner-woman`); the sixth, `construction-worker` (5,936 triangles), was built with `buildCloseFor` and placed on the street for the shot.

![Six people, front and back](r19_peds_sheet.jpg)

Faces: `shots/r19_faces_sheet.jpg` — **a 2× crop of the four 1280x720 face shots `shots/r19/r19_face1..4.png` (no new render)**. They show eyes with pupils, brows, nose, lips, lip line, ears, blush and hair (curls, bob, afro). The faces are still stylized: round heads, simple eyes and nose, flat blush spots.

![Faces, 2x crop](r19_faces_sheet.jpg)

## 3. Cars

Car kit triangle counts (`r19_cars3.out`, `__game.r19.kitInfo(slot)`):

| car | total | door seams + handles (`r19-car-kit`) | wheels: rim lip, hub, 5 spokes (`r19-wheel-kit`) |
|---|---|---|---|
| supercar | 1,876 | 480 | 1,392 |
| taxi | 2,116 | 720 | 1,392 |
| police | 2,020 | 624 | 1,392 |
| sedan-luxury | 1,876 | 480 | 1,392 |

Close-ups (`shots/r19_cars_sheet.jpg`): rims with lip, hub and five chrome spokes, chrome door handles and thin dark door/panel seams are visible on all four cars.

![Four car close-ups](r19_cars_sheet.jpg)

**Not delivered in this update:** wipers, mirrors with a housing, badges, light-cluster lens with a separate indicator, number plates, grille slats, and a visible car floor and seats through the glass. They were built, looked wrong at this scale (floating or cartoon-like pieces), and were removed before release. The base car model still shows a dark tray shape under the bumpers, dark bars over the taxi/police roof and slightly offset door panels at close range; a shot with the Round 19 kit switched off (`setOff(true)`) showed the same shapes, so they come from the base car model, not from the new kit.

## 4. Ground and paving

Visible in `shots/r19_ground_day.png` and `shots/r19_ground_night.png` (camera at 1.6 m, sheet below): paving slabs with colour variation and dark dirt joints, kerbs, tar seams across the lane, manhole covers, worn and broken lane paint, darker tyre-worn lane bands and road patches. The ground layer is R18 content (`round18.js`); Round 19 did not add new ground geometry, it is shown here again from the new low camera with the corrected AO.

## 5. Facades on Ocean Drive

`shots/r19_facade_day.png`, `r19_facade_night.png` (strip from across the street) and `r19_facade_close.png` (one hotel front): window frames with reveals, balconies with railings, AC units under windows, a fire escape, overhead cables, roof clutter, and shop signs with a frame and brackets. Same note as the ground: this is R18 content shown again with the corrected AO (the ghost band gone from the wall).

![Facades and ground, day and night](r19_facade_ground_sheet.jpg)

## 6. Neon and night

`shots/r19_neon_night_sheet.jpg`: GTA VI night reference, then `ref_b`, the facade strip at night and the ground at 1.6 m at night. Seen in the build: soft halo bloom around the OCEAN VIEW neon tubes, a pink wash of light on the wall around the sign, pools of pink and teal light on the pavement, warm window glow, and wet-road reflection streaks under the neon. Limits: the road reflections are additive screen-space streaks from the R18 layer, not planar mirror reflections; the pavement pools are light/material effects, not baked GI.

![Neon and night](r19_neon_night_sheet.jpg)

## 7. The five presets re-shot: side by side and pixel difference

Same five presets, same camera and time as v2.8.0 (`r19_shots2.out`, all `ok: true`, `errs []`). Difference = mean absolute difference per channel, 0–255, on the 1280x720 frames; "% > 10" = share of pixels with a channel difference above 10.

| preset | v2.9.0 vs v2.8.0 (MAD) | pixels > 10 | v2.8.0 vs GTA VI reference | v2.9.0 vs GTA VI reference |
|---|---|---|---|---|
| `ref_a` | **12.22** | 31.7 % | 82.83 | 83.70 |
| `ref_b` | **7.69** | 20.2 % | 62.67 | 63.05 |
| `beach_day` | **7.32** | 18.5 % | — | — |
| `beach_sunset` | **7.41** | 18.7 % | — | — |
| `beach_night` | **3.60** | 9.6 % | — | — |

The pixel difference against the GTA VI reference did **not** go down (ref_a 82.83 → 83.70, ref_b 62.67 → 63.05). That number mostly measures camera framing, lighting and colour, not street detail: the reference `Vice_City_24` shows a woman on a pink sports car in a plaza, our `ref_a` preset shows the hotel row from the road. It is reported because it was asked for; it is not evidence of a closer match.

![Ref A: reference, v2.8.0, v2.9.0](r19_compare_a.jpg)

![Ref B: reference, v2.8.0, v2.9.0](r19_compare_b.jpg)

![Beach presets before and after](r19_before_after_beach.jpg)

## 8. Budget per tier: draw calls, triangles, frame rate

Same probe before and after (`sc_r19_probe2.cjs`: start view after the preset shots, `renderer.info` of the last rendered frame, then a 4 s requestAnimationFrame count per tier). Before = v2.8.0 build at 14:52 (`r19_probe2.out`), after = v2.9.0 build at 18:26 (`r19_probe2_after.out`).

| tier | draw calls before → after | triangles before → after | fps before → after |
|---|---|---|---|
| low | 312 → **514** | 563,826 → **952,151** | 1.5 → 1.5 |
| medium | 1,376 → **631** | 2,435,493 → **1,112,863** | 1.0 → 1.0 |
| high | 700 → **590** | 1,326,311 → **1,369,866** | 0.75 → 0.75 |
| ultra | 1,448 → **914** | 2,920,411 → **2,386,762** | 0.75 → 0.75 |

- **Low tier got heavier:** +202 draw calls and +388,325 triangles. The extra AO layers (near groups in the AO buffer) and the strip detail are visible at low too. Frame rate did not change in this probe (1.5 fps) and low (514 calls, 952k triangles) is still below high (590 calls, 1.37M triangles).
- Medium, high and ultra got lighter in draw calls; medium and ultra also in triangles; high is 43.5k triangles heavier.
- Frame rate is unchanged at every tier (1.5 / 1.0 / 0.75 / 0.75 fps). This VM has no GPU (software GL), so these numbers are whole frames per 4 s and say nothing about a real graphics card; 60 fps on real hardware is **not** proven here.
- Preset-shot frame info (`renderer.info` right after the shot): `ref_a` 901 / 1,410,046 → 872 / 1,468,500; `ref_b` 1,422 / 2,387,421 → 1,378 / 2,453,133; `beach_day` 770 / 1,452,810 → 847 / 1,505,419 (calls / triangles).
- Same build, Round 19 switched off vs on at the `ref_a` pose (`r19_stats.out`, full frame counted from zero): high off 1,173 / 1,744,531, on 854 / 1,418,435; ultra off 1,200 / 1,844,750, on 883 / 1,518,662; low off 442 / 597,417, on 443 / 597,897; medium off 600 / 893,331, on 601 / 892,951. At high and ultra the Round 19 path has fewer calls and triangles than the old rig path it replaces, because the close body (5.6–5.9k triangles) is lighter than the rig (13.4–15.0k) for every pedestrian inside 15 m.

## 9. Staged, not delivered, not proven

- **Staged:** the strip actors, cars and strip content are seed-fixed and reset before each preset shot. City pedestrians and city traffic are the base game's and keep moving; the peds sheet used a spawned `construction-worker` body placed for the shot and a frozen frame.
- **Car parts not delivered:** wipers, mirrors, badges, lamp lens + indicator, plates, grille slats, visible floor and seats through glass (see section 3).
- **LOD range:** rig band 15–26 m (high) / 15–30 m (ultra), not 15–40 m.
- **Reflections:** wet-road neon reflections are screen-space streak cards, not planar reflections. Pavement light pools are material/light effects.
- **Look:** faces and bodies remain stylized low-poly shapes next to the GTA VI references; the close body has 5,616–5,936 triangles against a photoreal reference. The mean pixel difference to the reference did not improve (section 7).
- **Not proven:** Windows behaviour of `ViceHarbor.exe`, frame rate on a real GPU, physical controller input, and sound by ear. None of these can be tested in this Linux VM with software GL.
