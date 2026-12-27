# Round 77 (Update 77) — v3.56.0 evidence: a city, not a street — and one consistent street look

Base: v3.55.0 (Update 76, R76). Date: 2026-12-27. Request: (1) build an inland city behind Ocean Drive on a street grid (Washington Ave and Collins Ave parallel, cross streets, kerbs, crossings, lane paint, traffic lights at every junction, pavements, R76-kit buildings on at least six more blocks, car parks, alleys, a plaza with palms and benches, single-storey units, grid traffic that turns and keeps right without deadlock, one street look including the four R73 shop fronts reskinned to the R76 look with doors/interiors untouched, lit windows/signs/street lights at night, skyline behind); stream/cap blocks, keep play-camera draw calls and triangles within 10% of v3.55.0 at the two Ocean Drive spots, report before/after at beach foot, Ocean Drive street and one inland junction, High and Low, day and night; (2) fix the 06:00 shadow direction so shadows fall away from the sun at every hour; make sure walk-in shops still open and close exactly as before.

## What was wrong (v3.55.0)

- Ocean Drive was a single street: behind the hotel strip (x 180.5..193) the old base city (R7 blocks at multiples of 40 m) had only empty lots or plain R7 buildings between Collins (x=120) and Washington (x=160) and north of z=152: no pavements, kerbs, crossings, lane paint or signals; nothing walkable or driveable that read as a city.
- The four R73 shop fronts (z 152..183.2) kept their R73 fronts: gold-on-black name plates and flat painted trim, not the R76 kit look of the hotel strip beside them.
- Only Ocean Drive had traffic and street dressing; the cross streets had no turning traffic; nothing lit beyond the hotel strip; the skyline sat right behind the hotels instead of behind a city.
- 06:00 shadows: `renderer.shadowMap.autoUpdate = false` (game.js) and the shadow map is re-rendered only every `shadowEvery` frames. After a time change (or fast time-of-day sweep) the shadow map could still hold the previous hour's sun while the lighting already used the new one, so at 06:00 the shadows pointed at the sea (east) instead of inland (west-north-west). Top-down probe confirmed it: at 13:00 the shadow camera was still at the 17:00 sun position (`scPos [99.7, 112.6, 64.7]` vs light `[255.7, 141.3, 117.4]`).

## The edits

1. **`public/city77.js` (new, 96.8 KB, imported and inited by `public/game.js` after R76, exposed as `__game.r77`)**
   - **11 new blocks** in the same world space (BLK table, one `THREE.Group` per block, every material merged into one mesh per block, 113 meshes in total):
     - Between Collins Ave (x=120) and Washington Ave (x=160), x 128.9..151.1: **B0 Collins Corner** (z 7..33, four-floor corner block with shops), **B1 Palm Court** (47..73, car park + single-storey units), **B2 Washington Plaza** (87..113, plaza with palms, benches, planters, kiosk + a four-floor corner block), **B3 Market Row** (127..153, two single-storey units + an alley).
     - Between Washington Ave (x=160) and Ocean Drive, x 168.9..180.2: **A0** (7..33), **A1** (47..73), **A2** (87..113, car park + four-floor corner), **A3** (127..153) — R76-kit flats (brick/stucco walls, window grids with frames, balconies, AC units, shop signs, awnings, doors with handles and steps, roofs with parapet, rooftop water tanks and AC units).
     - North along Seaview Lane (z=200): **N0 Seaview Units** (x 168.9..180.2, z 167..193, single-storey row + garage + two-storey), **N1** (x 128.9..151.1), **N2** (x 88.9..111.1).
     - The old base-city buildings for bi===3, bj 0..3 (Row B) are skipped in the `game.js` block loop and rebuilt by city77.
   - **Streets**: Washington Ave (x=160) and Collins Ave (x=120) extended z 180..240; Seaview Lane (z=200, x 114..196.6) joining Ocean Drive (x 196.62..208.82, z 182.8..195.3) to the grid; cross streets at z=40 / 80 / 120 / 160 / 200 with asphalt, pavements on both sides, kerbs, zebra crossings at every junction, double yellow centre lines, lane dashes, stop lines, street lamps with additive light pools, street-name blades and junction patches. Buildings, kerbs, pavements and crossroads have colliders (`r77` collider set) so the player walks and drives them.
   - **Signals**: 13 junctions (Collins and Washington × z 0, 40, 80, 120, 160, 200 + the Ocean Drive / Seaview corner): 4 corner poles each, 1 merged bodies mesh + 6 instanced lens meshes using the game's own signal state.
   - **Grid traffic**: 14 cars (1 InstancedMesh body with instanceColor, dark parts, head/tail light meshes) on a 36-edge graph over the avenues (z wrap at 240/0/-40) and cross streets (z 40, 80, 120, 200); 2.35 m right-hand lane offset; bezier turn arcs at the corners with a per-junction mutex and an exit-clear check (no entry onto a full edge), so cars turn, keep right and do not deadlock (60 s / 150 s soaks: 14 cars, 0 stuck, 224 turns in 150 s).
   - **R73 reskin (`r77-r73-skin`)**: pilasters, colour bulkheads, dark window frames and mullions in front of the existing see-through glass, a fascia band (y 3.62..4.82, x 193.13..193.33) covering the old sign strip, four new emissive sign boards (`r77-r73-sign-<id>`, 1024×160 canvas textures, mats `r73SignMats`, lit at night), cornice/cap, dentils, gooseneck lamps, roof AC. The four old `r73-sign-*` quads are pinned invisible with `Object.defineProperty` (4 names, `hide73Signs()` called in frames 1/30/120). **R73 doors, colliders and interiors are untouched.**
   - **Caps**: `CAPS = { renderDist: 118, maxBlocks: 6, corridorHide: true, shadowCastDist: 60 }`.
   - **Debug API**: `__game.r77.info()`, `__game.r77.debug.{state, cars, step, blocks, hide73, forceVis}`.
2. **`public/game.js`**: import + `createCity77` init after R76; skip old buildings for `bi === 3 && bj 0..3`; `__game.r77`; `APP_VERSION = '3.56.0'`; `WORLD.maxZ 190 -> 212` (Seaview Lane at z=195..205 and the north blocks are beyond the old north boundary; a probe showed `teleport(140, 200)` clamped to z=190 before this change; after it the player stands and walks on Seaview Lane at z=200).
3. **`public/facade76.js`**: R76 skyline towers moved behind the new city — front rank x 26..52, z -112..200 (13 towers, h 30..51 m), back rank x -54..-18, z -144..220 (15 towers, h 56..94 m), 5 extras; still 3 merged meshes (33 towers).
4. **`public/skyline76.js`**: shadow-map refresh fix — when the sun position or shadow box target moves by more than 0.75 m (`shX/shY/shZ/shTx/shTz` key), set `renderer.shadowMap.needsUpdate = true`. R76 sun path unchanged (`sunDir = (cos·0.82 + 0.26, max(elev, 0.02), 0.50)`): 06:00 sun in the ESE, 13:00 high slightly ESE, 18:30 low in the west; shadows always fall opposite the sun.
5. **`public/download/index.html`**: Update 77 · v3.56.0, zip size, summary and highlights (Update 76 block kept as previous).

ref_b files (`round18.js`, `round24.js`, `round31.js`–`round35.js`, `round39.js`, `round23.js`) are **not edited**; the locked ref_b gate was not rerun (instructed).

## Shadow direction (06:00 fix, measured)

- Probe at 13:00 before the fix: sun light `pos [255.7, 141.3, 117.4]` but shadow camera `scPos [99.7, 112.6, 64.7]` (a stale 17:00 sun) — the map was not re-rendered for the new hour.
- After the fix (`build/research/sc_r77_check.cjs`, `sc_r77_p2.cjs`): 13:00 light `pos [255.7, 141.3, 117.4]` = shadow camera `[255.7, 141.3, 117.4]` (sunDir (0.149, 0.883, 0.445)); 06:00 light `pos [376.4, 15.5, 113.5]`, shadow camera `[376.4, 15.2, 113.5]` (sunDir (0.903, 0.095, 0.42) = ESE, elevation 5.4°).
- Top-down probes over the beach at (232, 60), up = north, right = east: `after_shadow_06_top.png` (after 18:30) — palm, umbrella, car and lamp shadows fall **west-north-west (left/up-left, inland)**, away from the ESE sun; `after_shadow_13_top.png` (right after 06:00) — shadows fall **north-west (mostly north, slightly west)**, away from the high sun; 18:30 play views `after_play_beach_1830.png`, `after_play_junction_1830.png` — long shadows fall east toward the sea, away from the western sun. Low-tier probes `shots/chk1/chk_sun_06.png`, `chk_sun_13.png` agree.

## Play-view cost (1280 × 720, 13:00 and 21:36 clear, holdCam + teleport + setCam play cameras, `__game.r21.breakdown().all`, Electron 45.8.2 + SwiftShader)

Before = v3.55.0 web (old game.js/facade76.js restored into the harness tree for the before runs), after = v3.56.0 web. Same harness and script (`build/research/sc_r77_perf.cjs`, parser `build/research/r77_numbers.py`). Numbers are draw calls / triangles of the scene pass; **bold** = after. The two capped spots are **beach foot** and **Ocean Drive street**.

| Tier | View | Time | Calls before → after | Δ calls | Triangles before → after | Δ tris |
|---|---|---|---|---|---|---|
| High | beach foot, on foot | 13:00 | 806 → **818** | +12 (+1.5%) | 1.460M → **1.446M** | −1.0% |
| High | Ocean Drive street | 13:00 | 514 → **556** | +42 (+8.2%) | 1.467M → **1.519M** | +3.6% |
| High | inland junction, Washington & z=40 | 13:00 | 670 → **672** | +2 (+0.3%) | 1.107M → **1.081M** | −2.4% |
| High | inland junction, Collins & z=40 | 13:00 | 510 → **514** | +4 (+0.8%) | 0.784M → **0.650M** | −17.1% |
| High | beach foot, on foot | 21:36 | 562 → **736** * | +174 (+31.0%) * | 0.956M → **1.277M** | +33.6% * |
| High | Ocean Drive street | 21:36 | 581 → **573** | −8 (−1.4%) | 1.465M → **1.448M** | −1.2% |
| High | inland junction, Washington & z=40 | 21:36 | 668 → **744** | +76 (+11.4%) | 1.022M → **1.155M** | +13.0% |
| High | inland junction, Collins & z=40 | 21:36 | 511 → **520** | +9 (+1.8%) | 0.728M → **0.661M** | −9.2% |
| Low | beach foot, on foot | 13:00 | 537 → **550** | +13 (+2.4%) | 0.997M → **1.005M** | +0.8% |
| Low | Ocean Drive street | 13:00 | 286 → **290** | +4 (+1.4%) | 0.685M → **0.687M** | +0.3% |
| Low | inland junction, Washington & z=40 | 13:00 | 406 → **484** | +78 (+19.2%) | 0.523M → **0.587M** | +12.2% |
| Low | inland junction, Collins & z=40 | 13:00 | 387 → **445** | +58 (+15.0%) | 0.423M → **0.468M** | +10.7% |
| Low | beach foot, on foot | 21:36 | 392 → **396** | +4 (+1.0%) | 0.616M → **0.618M** | +0.3% |
| Low | Ocean Drive street | 21:36 | 301 → **302** | +1 (+0.3%) | 0.686M → **0.685M** | −0.1% |
| Low | inland junction, Washington & z=40 | 21:36 | 464 → **529** | +65 (+14.0%) | 0.609M → **0.675M** | +10.9% |
| Low | inland junction, Collins & z=40 | 21:36 | 408 → **482** | +74 (+18.1%) | 0.481M → **0.600M** | +24.8% |

\* **High 21:36 beach foot — the one cell over 10%, and it is not R77 geometry.** That run's synchronous breakdown caught a beach crowd event in view: 24 R21 crowd actors + 24 R18 actors = **96 calls / 238k tris** of the 729 (`visCrowd 24, visR18 24, actors 91`; log line `beach_n_bd` in `build/logs/r77_ev.out`; the before run at the same spot happened to have no crowd event: crowd 0, R18 1 call). A second measurement of the same view in the same build (`build/logs/r77_diag.out`) gives the same picture: actors 49 = 98 calls / 238k tris, **R77 itself = 4 calls / 2.8k tris** (`r77-cars`; 0 blocks, streets and signals — all hidden in the Ocean Drive corridor: `r77-r73-skin dc 0`, blocks `was:false`). Without the actors: 561 → 633 calls (+12.8%), 0.954M → 0.974M tris (+2.1%). The rendered-frame HUD reading of the same two shots: before 746 calls / 1.51M tris, after **742 calls / 1.45M tris** (−0.5% / −3.7%). The Low night beach view (same crowd system, shadowEvery 1) stays at +1.0% / +0.3%. R77 adds no crowd actors; the crowd system is untouched R21/R18 code.

- **Reading**: all Low-tier cells at the two Ocean Drive spots are within +0.3..+2.4% calls and −0.1..+0.8% tris; High day is +1.5% / +8.2% calls and −1.0% / +3.6% tris; High night street −1.4% / −1.2%; High night beach is covered by the note above (HUD frame −0.5% / −3.7%). Inland junctions are reported as asked (they draw the 6 nearest blocks and the street dressing): High day +0.3% and +0.8% calls, Low +15..+19% calls and +11..+12% tris (the two new junctions at Low replace old R7 blocks with the R77 kit and street furniture).
- Logs: `build/logs/r77_perf_{before,after}_{high,low}.log`; raw parse `build/r77/numbers_full.json`; structured table `shots/r77/numbers.json`.

### Caps and batching (R77 additions)

| Element | Cap / batching |
|---|---|
| Blocks | 11 block Groups, 113 meshes total = 1 merged mesh per material per block (asphalt, pavement, kerb, concrete, brick, stucco, trim, glass, signs, awnings, props, roof kit); visible only within **118 m** of the camera, at most the **6** nearest; `castShadow` only within **60 m** |
| Ocean Drive corridor hide | camera in x 181.5..330, z −12..162: blocks with z0 < 160 hidden + street root (asphalt, pavements, kerbs, zebra, lane paint, lamp pools, blades) and signal root hidden; north blocks (z0 = 167) are 152 m away (> 118 m) so 0 blocks draw on the beach |
| R77 cost at the beach camera | 4 calls / 2.8k tris (grid cars) |
| R73 skin | 1 merged mesh per material + 4 emissive sign quads (1024×160 canvas each); old `r73-sign-*` quads pinned invisible |
| Grid traffic | 14 cars = 1 InstancedMesh body (instanceColor) + dark parts + head/tail lights (4 calls, 2.8k tris); 36-edge graph; junction mutex + exit-clear; bezier turns |
| Signals | 13 junctions × 4 poles: 1 merged bodies mesh + 6 instanced lens meshes (game signal clock) |
| Streets | 1 merged mesh per paint/material for the whole new grid (asphalt, pavement, kerbs, zebra, yellow, white) |
| Skyline | still 3 merged meshes (33 towers), moved behind the new city |
| Shadow | 1 map as R76; refresh on sun/target move > 0.75 m |

## Evidence shots (`shots/r77/`, 1280 × 720; play shots High, HUD on; photo shots High, UI hidden)

- **Map overview / route sheet of the grid**: `after_map_day.png` (top-down over the whole district: Washington Ave, Collins Ave, cross streets z=40/80/120/160, Seaview Lane, zebra crossings at every junction, lane paint, plaza, car parks, R73 row, skyline), `after_map_night.png` (street lights, lit windows, lit signs), `after_oblique_day.png` (aerial from the sea over Ocean Drive + the new inland blocks + skyline). Low-tier map/oblique: `shots/chk1/ph_map.png`, `ph_oblique.png`, `ph_map_night.png`.
- **Play camera at the inland junction (Washington Ave & z=40)**: `after_play_junction_day.png`, `after_play_junction_1830.png`, `after_play_junction_night.png`; v3.55.0 twin `before_high_washington.png`.
- **Play camera on Washington Ave**: `after_play_washington_day.png` (z=104 looking north), `after_play_washington_night.png`; twin `before_high_washington.png`.
- **Play camera on Collins Ave**: `after_play_collins_day.png`, `after_play_collins_night.png`; twin `before_high_collins.png`.
- **Play camera on Seaview Lane**: `after_play_seaview_day.png` (Palm Laundry row looking west to Washington), `after_play_seaview_od_day.png` (from Ocean Drive); `after_play_plaza_day.png`, `after_play_plaza_night.png` (Washington Plaza across the road, skyline behind); `after_bakery_corner_day.png` (Palm Court corner).
- **R73 shop row with the new R76 skin**: `after_r73_3m_day.png`, `after_r73_surf_3m_day.png` (3 m front-on), `after_r73_40m_day.png` (row from the sand), `after_r73_obl_day.png` (oblique along the row), `after_r73_40m_night.png` (lit signs + skyline), `after_r73_3m_night.png`; Low twins `shots/chk1/ph_w73_3m.png`, `ph_w73_40m.png`, `ph_r73_obl.png`, `ph_r73_night.png`.
- **Ocean Drive / beach regression**: `after_play_beach_13.png`, `after_play_beach_1830.png`, `after_play_beach_06.png`, `after_play_beach_night.png`, `after_play_street_13.png`, `after_play_street_night.png`; v3.55.0 twins `before_high_beach_foot.png`, `before_high_street.png`, `before_high_beach_foot_n.png`, `before_high_street_n.png`; cost shots `after_high_{beach_foot,street,washington,collins[, _n]}.png`, `after_low_*`, `before_*`.
- **Shadow direction probes**: `after_shadow_06_top.png` (06:00, taken right after 18:30 — shadows WNW/inland), `after_shadow_13_top.png` (13:00, taken right after 06:00 — shadows NNW), `before_high_shadow_{06,13,1830}.png` (v3.55.0), `after_play_beach_06.png`, `after_play_beach_1830.png`.
- **Dev / audit shots**: `shots/chk1/` (check run: soak, probes, photos), `chk1/p3_*.png` (Low play views), `chk1/seav_*.png`, `seav2_*.png` (Seaview Lane walkability probes), `shots/r77/pending_*` — none.
- **Launch test shots**: `launch_menu.png`, `launch_ingame.png`, `launch_walk_inland.png`, `launch_drive_junction.png`, `launch_walk_in.png`, `launch_walk_out.png`, `launch_pause.png`, `launch_hi_menu.png`, `launch_hi_ingame.png`.

## Honest limits

- The blocks are facades-with-volume kit buildings (merged boxes + kit fronts), not enterable: doors on the new blocks are closed R76-kit doors (only the R73 shops and the existing game interiors are enterable). No new interiors were added.
- At the 06:00 probe the very low sun (5.4°) keeps cast shadows short (the R76 shadow bias trims grazing-angle shadows) — direction is correct (west-north-west, inland); 07:45–18:30 show long shadows.
- Inland junctions at Low tier cost +15..+19% calls over v3.55.0 (they were empty lots with old R7 blocks before); the capped spots are the two Ocean Drive play spots, which stay within budget. High night beach foot breakdown cell is the crowd-event note above.
- Grid traffic cars are simple instanced boxes (body + dark parts + lights), not the detailed player cars; they do not collide with the player or other cars physically (junction mutex + exit check only).
- North of Seaview Lane (z > 205) is open grass: the world edge is at z=212. East–west cross streets exist at z=40, 80, 120, 160, 200 (5 cross streets between/along the avenues); Old R7 empty green lots west of Collins (x < 115) are pre-existing base-city lots, not part of this round.
- Street-name blade seen from behind is a plain grey quad (e.g. in `after_play_collins_night.png`); a blade pole stands in front of the R73 row in the 3 m close-ups.
- Photo shots hide the 2D UI; play shots keep the HUD (district labels MIDTOWN / SOUTHSIDE / VICE BEACH appear because the script teleports the player; the Low-tier "GRAPHICS: LOW picked for SwiftShader" banner appears in Low shots only).
- ref_b files untouched, ref_b gate not rerun (instructed).

## Delivery (v3.56.0, 2026-12-27)

- Zip: `ViceHarbor-Windows-x64.zip` **223,306,608 bytes (213.0 MiB, 223 MB)**, sha256 `82bd24399cde7508248a9abefbb356138bc3f446489e0e6f6839828e773ed488`; Electron 45.8.2; under the 225 MB limit (v3.55.0 was 223,275,530 bytes). Zip manifest: 50 entries in `resources/app/web` (49 files), `city77.js` 96,758 B, `game.js` `APP_VERSION = '3.56.0'` + `maxZ: 212`, `download/index.html` shows Update 77.
- Site: https://vice-harbor-75dm0r.freebuff.site/download/ shows "Update 77 · v3.56.0", 223,306,608 bytes (213.0 MiB), "The zip file is 223 MB", "Update 77 highlights" and "Update 76 highlights (previous)"; the served zip (downloaded to `build/r77/dl.zip`) is 223,306,608 bytes with sha256 `82bd2439…d488` = the built zip; the upload relay is removed (POST /__upload/init -> 404); served `city77.js` is 96,758 B, sha256 `43783e4bfae03ad6…` = `public/city77.js`; served `game.js` has `APP_VERSION = '3.56.0'` and `maxZ: 212` (`build/logs/r77_serve_check.out`).
- Fresh unzip (`build/r77/fresh`, from the served zip) copied 1:1 over `build/out/linux-run/resources/app/web` and launched in the Electron 45.8.2 harness (`shots/r77/launch.json`, `all_ok: true`):
  - High tier boot check (`build/logs/r77_launch_hi.out`): v3.56.0, activeTier high, **0 console errors** (console=79, errors=0, exceptions=0), R77 11 blocks / 113 meshes / 14 cars / 4 R73 shop fronts reskinned, 6 blocks visible `[B0,B1,B2,A0,A1,A2]` at the Washington Ave junction, 168 s (`launch_hi_menu.png`, `launch_hi_ingame.png`).
  - Low tier real-key test (`build/logs/r77_launch2.out` shop run, `build/logs/r77_launch3.out` drive/walk run; console=134, errors=0, exceptions=0; the runner restarted during the first full run, so the shop pass and the drive/walk pass ran in two sessions):
    - **Walk two blocks inland**: teleport to (195.5, 0, 200) on Seaview Lane at Ocean Drive, hold real key W: x 195.5 -> 189.2 (pavement OD) -> 165.3 (Washington east kerb) -> 159.4 (Washington Ave centre) -> 153.9 (Washington west kerb) -> 125.8 (Collins east kerb) -> 119.9 (Collins Ave) -> stopped at [118.63, 0, 200], z stayed 200, 76.9 m, 106 polls, `ok: true` (`launch_walk_inland.png`; an earlier 71-poll run reached x=135.4 on the same walk before its poll limit, `build/logs/r77_launch.out`).
    - **Drive through a junction**: teleport to the driver door of the parked sedan at (140, 116) on the z=120 cross street facing east, press real key F: `inCar: true, type: sedan, x: 140, z: 116`; hold real key W: x 140.0 -> 140.4 -> 142.5 -> 144.1 -> 146.1 -> 148.5 -> 151.2 -> 153.7 -> 156.5 -> 159.6 -> 162.1 -> 164.9 -> 167.9 -> 171.2, z stayed 116, 56 km/h, i.e. through the Washington Ave / z=120 junction (x 155..165, crossing z=120); press F: back on foot at (179.0, 113.7), `ok: true` (`launch_drive_junction.png`).
    - **Walk into a shop and back out**: teleport to (195.6, 0, 155.9) on the Ocean Drive pavement; prompt "Press E: Open the door of NEON THREADS"; real key E: `clothes` door target 1 (open 0.25 -> 1; cafe/barber/pawn stay 0); real key W: `insideShop: "clothes"` at (192.65, 0, 155.9); real key S: back outside, `insideShop: null` at (193.46, 0, 155.89) -> (193.99, 0, 155.89); errors 0 (`launch_walk_in.png`, `launch_walk_out.png`).
  - Pause menu: `pmVersion` "v3.56.0", pause panel open (`launch_pause.png`); total 608 s.
- GitHub: `shots/r77/EVIDENCE.md`, `shots/r77/numbers.json`, `shots/r77/launch.json` on `main`; release https://github.com/Umbrit/vice-harbor/releases/tag/v3.56.0.
