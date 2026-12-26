# Round 73 (Update 73) — v3.52.0 evidence: shops you walk into + play-view lag cut

Base: v3.51.0 (Update 72, R72). Date: 2026-12-26. Top priority this round was Amrit's request: "CANT U WALK INTO ANY SHOPS I DONT WANT STUPID TELEPORTERS IT NEEDS TO BE LIKE REAL LIFE!" — plus the jobs on far car shells, crowd draw calls and GTAO cost, measured at the play camera. No ref_b file (round18, round24, round31–round35, round39; round23) was edited and the ref_b gate was not rerun (instructed).

## What was wrong

| # | Reported | Cause found |
|---|---|---|
| 1 | Shops teleported the player | every shop opened a separate interior scene: `enterInterior(id)` hid the world, faded, loaded `interior*` data and put the player at a fixed spot; there was no door, no opening in any wall, no shop you could walk into |
| 2 | No shop front you can enter on the street | the Ocean Drive fronts were solid facade panels (window texture + sign); the only openings were the old teleport triggers; no hinge, no door collider, no interior behind the glass |
| 3 | Lag from far cars | every car past 7 m used one merged shell of ~20k triangles (`vh-body-full`); no farther level existed, so 28 far shells cost 102 calls / 752k triangles (39 % of the beach-foot view) |
| 4 | Lag from the crowd | 46 R21 crowd + 41 R18 actors were drawn in full on Ocean Drive even when behind the camera or 80 m away: 227 calls / 558k triangles (31 % of the street view) |
| 5 | GTAO cost | the GTAO normal+depth and AO passes ran at full frame size (146 calls / 315k triangles on the street view, 73 calls / 163k on the beach) |

## The edits

1. `public/shops73.js` (new, ~52 KB) — `createWalkInShops(ctx)`: four walk-in shop units in the **main scene** on the west side of Ocean Drive south of BAYSHORE (fronts face east at x 193.0; units z 152.0–159.8, 159.8–167.6, 167.6–175.4, 175.4–183.2; 7.8 m wide each; pavement x 181–196.3, kerb, road continuation z 151.6–184.6). No `enterInterior`, no fade, no scene switch, no camera swap.
2. `public/game.js` — R73 import/init (`R73.tick(dt)` after the R39 tick), `interior:` flag in `updateAudio` now also true inside a shop, `decimateGeo73()` + `carLod73` far shells, car LOD loop with 3 levels + caps + behind-camera skip, crowd cull (behind-camera plane, padded 5-point frustum, distance), `window.__r73Stats` / `__game.r73Cull()`, `__game.r73*` test API, `APP_VERSION '3.52.0'`.
3. `public/realism.js` — GTAO half resolution wrapper (`gtaoResScale = 0.5`, wrapped `gtao.setSize`), `post.setQuality({ gtaoRes })`.
4. `public/download/index.html` — Update 73 · v3.52.0 page (Update 72 kept as previous).

## The four shops (all on Ocean Drive west side, fronts at x 193.0)

| # | Name | Unit (z) | Door z | Sells | Effect | Interior (10.0 × 7.2 m, ceiling 3.3 m) |
|---|---|---|---|---|---|---|
| 1 | **NEON THREADS** | 152.0–159.8 | 155.9 | tees $35: White, Navy, Coral, Mint | bought tee is worn at once (`player.shirtColor` + avatar shirt material) | lavender walls, tile floor, 3 racks, folded-tee table, fitting booth, mirror, counter + register, clerk (business-woman), 3 ceiling panels, 1 point light, 2 window displays |
| 2 | **SUNSET CAFE** | 159.8–167.6 | 163.7 | coffee & cupcake $12 (+25 health), burger & fries $15 (+40 health), cold soda $8 (+15 health) | health restored | checker floor, long pink-front counter, glass cake/burger case, espresso machine, menu board, glass fridge with 15 drinks, 2 tables + 4 stools, 3 pendant lamps, clerk (casual-woman), 2 ceiling panels, 1 point light, 2 window displays |
| 3 | **CLIPPER & CO** | 167.6–175.4 | 171.5 | haircut $25 | avatar hair colour cycles (6 colours) | teal walls, small checker floor, 2 red barber chairs on chrome bases, 2 mirrors with bottle shelves, waiting bench, cabinet, spinning barber pole outside, barber (casual-man), pendant bulbs, 1 point light, 2 window displays |
| 4 | **BAY ELECTRONICS & PAWN** | 175.4–183.2 | 179.3 | burner phone $150 (clears wanted), body armour $120 (armour 100) | wanted set to 0, armour set to 100 | dark green walls, concrete tiles, 4-row shelf wall (CRT TVs, radios, speakers, guitar, boxes), glass display counter (phones, watches), gondola, body-armour rack, neon board, clerk (business-man), 3 ceiling panels, 1 point light, 2 window displays |

Not enough money → message, nothing charged. No other shop front in the city was changed; the old downtown shops are untouched.

## How the walk-in works (source level)

- **Door:** every unit has a real doorway opening 1.70 × 2.45 m with a hinged glass leaf: frame stiles/rails, kick plate, glass pane (reflective, transparent), pull handles on both sides. The E spot sits at (193.45, 1.0, door z). E toggles: the leaf swings 1.78 rad (102°) **inward** around its hinge at 2.5 rad/s eased. Latch sound (`SoundMixer.door(true, 0.22, dist)`) + two-tone door bell (WebAudio) on open, softer click on close.
- **Collider:** `S.doorCol` is a box in the doorway while the door is shut; it is spliced out of `colliders` the moment the door opens and put back when it closes. The door only closes when the player is not standing in the doorway; auto-close 5 s after the player is > 2.2 m away and outside.
- **Walk in / out:** the player's own on-foot controls carry him across the threshold; x 193.0 is the front wall plane and the room runs back to x 182.7 (front walls are the same wall that carries the sign, so the street stays visible through the doorway and through both display windows and the glass door). `currentInterior` stays `null` and `insideShop(id)` reports the room; entering shows "NAME — TAG" + chime and the sound mixer switches to its interior enclosure.
- **Staff / light / night:** one staff member per shop (`R.instantiateCharacter`), idle animation, only visible within 40 m. One point light per shop (13 cd by day, 25 cd at night). Signs are emissive (0.12 → 1.07 at night), the barber pole spins and glows, and one merged additive mesh puts the warm light spill on the pavement (opacity = night × 0.46).

## Walk test with real keys (High tier, 1280 × 720, log `build/logs/r73_walk_final.log`, 0 errors)

| Step | Action | Result |
|---|---|---|
| 1 | player at (195.6, 155.9), facing the NEON THREADS door | prompt "Press E: Open the door of NEON THREADS"; door 0.00 → after E: 1.00 open; shot `after_02_door_open_clothes.png` |
| 2 | **W held** until x < 192.7 | player at (192.15, 155.9), `insideShop: clothes`, `currentInterior: false` — walked in; shot `after_03_inside_clothes.png` |
| 3 | E at the rack | "Buy the White tee — $35": money 600 → 565, shirt #2e86de → #f2f0ea |
| 4 | E at cafe counter | coffee & cupcake $12: money 565 → 553; shot `after_05_inside_cafe.png` |
| 5 | E at barber chair | haircut $25: money 553 → 528; shot `after_07_inside_barber.png` |
| 6 | E at pawn counter | burner phone $150: money 528 → 378; shot `after_09_inside_pawn.png`, `after_10_inside_pawn_looking_out.png` (street + sea through the doorway) |
| 7 | **W held** out through the pawn doorway | x 192.65 → 193.36 → 193.86 outside, `insideShop: null`, `currentInterior: false`; shot `after_11_after_walk_out_pawn.png` |
| 8 | later | clothes door auto-closed (clothes 0/0, player far away); cafe, barber, pawn stayed open while the player was near; night: all doors 1, signs lit, spill visible (`after_12_row_night.png`, `after_13_front_night_door_open.png`) |

Fresh-unzip launch test of the shipped v3.52.0 build (harness launch: version 3.52.0, tier high, 0 console errors, E opens the door, W walks in): see Delivery.

## Play-view cost (1280 × 720, 13:00 clear, holdCam + teleport + setCam, `__game.r21.breakdown()` scene pass)

Before = v3.51.0 web tree (`build/r72/fresh/…/web`), after = v3.52.0. Same scenario `sc_r73_perf.cjs`, same cameras as R72: beach foot `teleport(240.2, 42); setCam(1.30, 0.055)`; Ocean Drive street `teleport(202.0, 47); setCam(0.30, 0.04)`.

| Tier | View | Before calls / tris | After calls / tris | Cut |
|---|---|---|---|---|
| High | beach foot | 878 / 1.941M | **849 / 1.429M** | −3.3 % calls, −26.4 % tris |
| High | street | 703 / 1.781M | **547 / 1.267M** | −22.2 % calls, −28.9 % tris |
| Low | beach foot | 550 / 1.089M | **551 / 0.995M** | ±0 % calls, −8.6 % tris |
| Low | street | 381 / 0.936M | **276 / 0.572M** | −27.6 % calls, −39.0 % tris |

Components (High, calls / tris; "before → after"):

| View / category | Before | After |
|---|---|---|
| Street — crowd actors (R21 crowd + R18 actors, `all − noActors`) | 227 / 558k | 72 / 179k |
| Street — R21 crowd | 117 / 286k | 44 / 110k |
| Street — R18 actors | 110 / 273k | 28 / 70k |
| Street — cars | 109 / 542k | 108 / 407k |
| Street — GTAO normal pass (`all − noGTAO`) | 146 / 315k | 112 / 231k (same passes, **half the pixels**) |
| Beach foot — cars | 102 / 752k | 72 / 279k |
| Beach foot — parked R18 | 64 / 447k | 49 / 173k |
| Beach foot — queue | 11 / 101k | 4 / 23k |
| Beach foot — GTAO normal pass | 73 / 163k | 73 / 144k (half the pixels) |

Cull counters from the same runs (`__game.r73Cull()`): High street: actors shown 25, culled 63 (behind camera 61), car shells 12, car far shells 12, lodD 26, caps 20/12. High beach foot: car shells 12, far shells 12. Low street: actors shown 10, culled 25 (behind 23), car shells 7, far shells 6, lodD 16, caps 8/6. Low beach foot: far shells 6.

What produced the cut:
- **Car LOD chain:** near (< 7 m) full parts → merged shell (< 26 m High / 21 Medium / 16 Low, capped at 20/14/8 per view) → decimated far shell (`decimateGeo73`, vertex clustering 13.5 cm, one geometry per slot, capped at 12/9/6 per view) → dropped beyond `carRange`. Cars are sorted by distance, nearest get the slots; cars clearly behind the camera plane (dot < −6.5) are skipped.
- **Crowd cull:** R18/R21 actors behind the camera plane by more than 1.6 m are not drawn; farther than 18 m they get a real frustum test with a 1.3 m padded 5-point probe; beyond 66 m High / 54 Medium / 40 Low they are not drawn. Nobody is removed from the world.
- **GTAO half res:** AO + normal/depth buffers at 0.5 × frame size on High/Ultra, upsampled in the AO blend; Medium and Low already have GTAO off. `post.setQuality({ gtaoRes: 1.0 })` restores full size. Note: this slightly softens AO in the locked ref_b frame; ref_b was not rerun (instructed).

Full-frame HUD (bottom-left line; adds shadow pass, bloom, HUD, which re-render on their own cadence — the HUD swings by one shadow pass, so the scene breakdown above is the comparable number):

| Tier | View | Before HUD | After HUD |
|---|---|---|---|
| High | beach foot | 853 calls / 2.16M tris | 750 calls / 1.43M tris |
| High | street | 751 calls / 2.12M tris | 856 calls / 2.81M tris (HUD frame happened to include the shadow pass) |
| Low | beach foot | 501 calls / 0.94M tris | 400 calls / 0.64M tris |
| Low | street | 406 calls / 1.12M tris | 299 calls / 0.74M tris |

Frame time: this VM has only software GL (SwiftShader), about 0.1–0.3 fps; HUD ms High 17.6–18.4 s, Low 8.6–11.7 s before and after — **not a GPU measurement**. No frame-time claim is made for Amrit's PC. The geometric cost cut (−26 % to −39 % triangles at the play camera on the scenes where the crowd and far cars are visible, half-res AO) is the measurement.

Tier the game picks by itself: AUTO run on this VM (SwiftShader) → `active: low`, boot scale 0.62, controller stepped to 0.50 because the software frame is over 16.6 ms (`build/logs/r73_auto.log`). On a discrete GPU (Amrit's RTX-class PC) `classifyGPU()` gives **High**, scale 1.0.

## R72 gains kept

No R72 edit was reverted: water/shelf/foam (`realism.js` createWater), character + van detail maps, `dayExp` 0.70 (`round26.js`), terrain, hotel row, palms and sky are unchanged. The two R72 play views (`before/after_*_beach_foot.png`, `_street.png`) show the same look before and after this round; the new shop row sits south of BAYSHORE, outside those two cameras.

## Images in this folder

- Walk (real keys, High): `after_01_approach_clothes.png` (prompt), `after_02_door_open_clothes.png`, `after_03_inside_clothes.png`, `after_05_inside_cafe.png`, `after_07_inside_barber.png`, `after_09_inside_pawn.png`, `after_10_inside_pawn_looking_out.png`, `after_11_after_walk_out_pawn.png`, `after_12_row_night.png`, `after_13_front_night_door_open.png`. (Taken before the last window-display / mirror / light tweak; `front_*` below are from the final code.)
- Fronts, final code: `front_01_clothes_day.png`, `front_02_cafe_day.png`, `front_03_barber_day.png`, `front_04_pawn_day.png`, `front_05_clothes_night_playcam.png` (the district-title banner "VICE BEACH" overlaps the top of the signs in the day shots).
- Play views: `before_high_beach_foot.png`, `after_high_beach_foot.png`, `before_high_street.png`, `after_high_street.png`, `before_low_beach_foot.png`, `after_low_beach_foot.png`, `before_low_street.png`, `after_low_street.png`.
- Crops sheet: `r73_crops.png`. Raw numbers: `numbers.json`. Launch: `launch.json`, `launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_pause.png`.
- `ev_01..ev_10*.png` are earlier development shots (dusk, old code) — ignore.

## Delivery

- Zip rebuilt at level 6 from the fresh web tree: **223,222,031 bytes (212.9 MiB, 223 MB)**, sha256 `3edaa2217fe182354acbbd4543a12cd00e4905a3c4697ce3c58c25decee7f817` (`build/r73_zipinfo.json`). Under the 225 MB limit.
- Served zip: downloaded https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip → 223,222,031 bytes, sha256 equal (`sha_match: true`, `build/r73/launch.json`).
- Live download page https://vice-harbor-75dm0r.freebuff.site/download/ : `Update 73 · v3.52.0`, `223,222,031 bytes (212.9 MiB)`, `The zip file is 223 MB`, `<h3>Update 73 highlights</h3>` with the shop list and numbers, `Update 72 highlights (previous)` kept below.
- Fresh unzip → `build/r73/fresh/ViceHarbor-Windows-x64` (from the served zip): `APP_VERSION '3.52.0'`; the personal edition was never locked in this flow. The Windows exe cannot run on this Linux VM; the unzipped `resources/app/web` tree was copied 1:1 over the Electron 45.8.2 harness and launched (`sc_r73_launch.cjs high`, log `build/logs/r73launch.out`):
  - menu `Click to play`, ready in 42 s, unlocked, **in game version 3.52.0, tier high, 0 console errors** (console=76 errors=0 exceptions=0 logErrors=0 loadingFailed=0), `__game.r73()` present;
  - walk-in on the shipped build with real keys: prompt `Press E: Open the door of NEON THREADS` → E → door target 1 (opening, 0.25 after 3.5 s of software frames) → **W held** → player at (192.65, 0, 155.9), `insideShop: clothes`, `currentInterior: false` (no teleport, no fade, no scene switch);
  - pause menu shows `v3.52.0`; shots `launch_menu.png`, `launch_ingame.png`, `launch_walk_in.png`, `launch_pause.png`.
- GitHub release v3.52.0 (latest) created from main after the evidence commit.

## Needs from Amrit

1. Download the new zip from the download page and run it on the Windows PC (discrete GPU → High tier).
2. Walk south along Ocean Drive past the BAYSHORE hotel: the four new shops are in one row on the right-hand (west) side. Press **E** at a door, walk in with **W**, buy with **E**, walk out. Tell me if any door, shelf or counter feels wrong or if a price / item is missing.
3. Tell me what FPS the HUD shows at Vice Beach and on Ocean Drive now (before this update: your High view had 102 calls / 752k tris in far cars and 227 calls / 558k in the crowd).

## Files

Source: `public/shops73.js` (new), `public/game.js`, `public/realism.js`, `public/download/index.html`.
Scenarios / tools: `build/research/sc_r73_walk.cjs`, `sc_r73_shots.cjs`, `sc_r73_fronts.cjs`, `sc_r73_perf.cjs`, `sc_r73_auto.cjs`, `sc_r73_launch.cjs`, `r73_perf_all.sh`, `r73_numbers.py`, `r73_dlhtml.py`, `r73_update_dl.py`, `r73_zip.sh`, `r73_crops.py`, `r73_launch_parse.py`.
