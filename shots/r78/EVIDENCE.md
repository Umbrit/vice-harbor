# Round 78 (Update 78) — v3.57.0 evidence: real-feeling guns and police, and a cheaper inland Low tier

Base: v3.56.0 (Update 77, R77). Date: 2026-12-27. Request: (1) guns that feel real: visible animated weapon, impacts, aiming, per-gun sounds; (2) police that feel real: a shot calls them, stars 1→5, cruisers, officers who get out, take cover and use weapons, chase on foot and in cars, ram/box in, hiding → search → star drop, arrest; (3) both in the play view with real keys, day and night, cheaply (caps + pools, flat frame cost); (4) trim the inland Low-tier cost back to about v3.55.0 at the two inland junctions, Ocean Drive spots unchanged; (5) evidence in `shots/r78` + numbers; (6) ship v3.57.0 (zip < 225 MB, served = built, page shows Update 78, GitHub release).

## The edits

1. **`public/crime78.js` (new, 70.1 KB, `createRound78(ctx)`; imported and inited by `public/game.js` after R77, exposed as `__game.r78` / `__game.r78State()`)**
   - **Guns**: 7 models built from primitives (12 parts max each: slide/bolt, barrel, frame, grip, trigger, magazine, sights, hammer, ejection port…), one per R10 weapon class, drawn on the live player's `Hand_R` bone. Draw / holster animation, idle carry, walk and run carry (pistol one-hand, long guns shouldered), aim (arm raise + body settle, `aimK` 0→1), fire: muzzle flash mesh (1 frame flash), slide/bolt cycling, visual kick, shell casing, camera recoil kick + settle (R9 fire kick), dry/empty, reload: mag drops out (visible for the first 0.32–0.54 of the reload), seat, slide release; ammo and reserve from R10. Per-gun sounds: shot body + tail, street echo (`gunEcho` in `public/sound.js`), distant echo, casing, mag out / mag in / slide clicks.
   - **Impacts**: ray classifies the surface — `wall`, `glass`, `sand`, `metal`, `car`, `ped`, `cop` (`wall` = walls/trim/signs, `glass` = R77 shop fronts/windows, `sand` = the beach, `metal` = railings, poles, car bodies). Bullet-hole + dust decals on walls (pool 4), sand puffs (pool 6), sparks (pool 8) on metal, glass hole/crack decals (pool 8) + shard burst (pool 10) and the shop pane breaks; hit reaction on peds (stagger + drop), hit markers, head shots (higher multiplier), range falloff (pistol 34 m falloff, long guns longer).
   - **Aiming**: crosshair that opens with the real spread; spread = base + movement (0.537° standing with the .45 → 0.895–0.955° running, move term 0.60–0.74°) + per-shot bloom (max 1.8°), which cools between shots; `spreadShot` hook widens the actual R10 shot spread, `damageMul` applies range and head/limb multipliers in `shoot()`.
   - **Police**: `policeSpawn` places responding cars on the grid near the player (junction nodes); stars 1→5 already drive R16/game.js escalation — R78 adds on top: officers per cruiser by star level (pistol → smg → rifle/shotgun at higher stars: `deployCops`, up to 2 per car, max 8 on foot), officers get out, pick cover spots behind car doors / walls (8 cover spots), take cover, pop out for aimed bursts (tracer pool 6, burst max 3, weapon damage/accuracy/length per weapon), bound forward between cover, cuff at close range (`arrested`), cruisers pick pursuit nodes through the grid (`navAim`), chase on foot, ram / box in (`postCar`), roadblock ahead at 3+ stars, search mode when the player has been hidden for >2.2 s (`mode: 'search'`, `S.police.searches`), return to chase when seen.
   - **HUD**: search tag `#r78-search` ("SEARCHING / STAY OUT OF SIGHT" + progress bar) under the R16 search box, hit markers, crosshair, ammo/reload text in the existing R10 spot; camera recoil.
   - **Caps**: `CAPS = { gunModels: 7, gunPartsPerModel: 12, muzzleFlashMeshes: 1, glassDecals: 8, glassShardsFx: 10, sparksFx: 8, sandPuffsFx: 6, dustFx: 4, glassBreakPerShot: 1, impactRayPerShot: 1, bloomMaxDeg: 1.8, footCops: 8, officersPerCar: 2, officerWeapons: 4, copTracerPool: 6, copBurstMax: 3, districtNodes: 18, searchCars: 6, roadblockUnits: 2, maxUnits: 9 }`. Every pool is created once at init (hidden) or on first use and reused; no per-shot allocations beyond a pooled decal/fx slot.
   - **Debug API**: `__game.r78.{state, police, freeze, unfreeze, gun, impact, caps, teleportCam, lookFrom, spreadAt, pgInfo, tickProbe, handAxes, …}`.
2. **`public/game.js`**: R78 import + init after R77 (`__game.r78`, `__game.r78State`, ctx getters `playerChar`/`playerGun`); hooks: `spreadShot` + `damageMul` + `onMiss` + `onShot` in `shoot()`, `footTick` in `updateFootCops`, `navAim`/`postCar`/`spawnRoadblockAhead`/`deployCops` in `updatePolice`, `policeSpawn` in `spawnPolice`, `tick` at the end of the frame loop; `APP_VERSION = '3.57.0'`; **`hasClearLine` now also tests the R77 block footprints (`C77.blocksAt`)** so the inland blocks block line of sight (needed for hiding / star drop inland — before this the cops saw through the new blocks); `__game.r78` + `__game.r78State`.
3. **`public/sound.js`**: `gunEcho` — street echo tail with a trigger log (`this.trigLog`), per-gun colour, cheap (one buffer source + gain + delay per shot).
4. **`public/city77.js`**: Low-tier trim — `CAPS_LOW = { renderDist: 100, maxBlocks: 3, corridorHide: true, shadowCastDist: 60, merged: 'trim+metal+leaf+awning', pools: false }` (High unchanged: `renderDist 118, maxBlocks 6`); per block the trim + metal/leaf/awning materials are merged into one mesh (`r77-<id>-mix`, was 4 meshes) and the pools are skipped; `blocksAt(x, z)` footprint test for line of sight.
5. **`public/download/index.html`**: "Update 78 · v3.57.0", new summary paragraph + "Update 78 highlights" list, zip size refreshed (`r77_page_bytes.py`).

`ref_b` files (round18, round24, round31–35, round39, round23) are untouched.

## Guns — checked in the play view with real input

All from the running game (Electron 45.8.2 + SwiftShader, LOW and HIGH, `build/research/sc_r78_ev*.cjs`), real right-click / left-click / R key via the harness mouse and keyboard, not test hooks:

| What | Seen |
|---|---|
| Weapon visible and attached | `gun.visible: true`, `meshesVisible: 8` (p45), `pgInfo().pg: true` (hidden R10 gun), on the live hand bone; `side_idle.png`, `weapon_idle.png` |
| Draw / aim | RMB: `state: 'ready'`, `aimK: 1` (arm raise + settle); `weapon_aim.png`, `side_aim.png` |
| Fire | real LMB: muzzle flash frame (`weapon_fire.png`, `side_fire.png`, `night_weapon_fire.png`), slide back / kick, shell casing; camera kick + settle |
| Reload | real R: `reloads: 1`, ammo 12, reserve 247 → 246; `Reloading…` mid (`reload_mid.png`), magazine out (`reload_out.png`, `reload_side.png` — the magazine is visibly out of the grip in the side close-up) |
| Spread | `spreadAt('p45')` standing 0.537° (move 0), running 0.895–0.955° (move 0.60–0.74°), first-shot bloom 0.126°, cap 1.8° (`build/logs/r78_launch.out`, fresh unzip); crosshair opens in the aim shots |
| Glass | shot at the Palm Laundry pane: `surfaces.glass`, `obj: r77-B0-shop`, decal + shards, 1 → 3 active decals, `stars_1.png` shows the shard burst at the crosshair; `impact_glass_play.png` |
| Wall | aim up (`pitch 0.36`): `kind: 'wall'`, `y 3.08–3.10`, `obj: r77-B0-mix` (upper facade = wall); hole/dust decal at the crosshair (`impact_wall_play.png`) and a hole close-up (`impact_wall_closeup.png`) |
| Sand | beach at (240.2, 42), real click: `kind: 'sand'` at (237.5, 0.05, 40.4), `surfaces.sand: 1` (`r78_launch_hi.out`, fresh unzip) |
| Glass close-up | `impact_closeup.png` (photoCam): cracked pane with the hole decal |
| Night | `night_weapon_fire.png`, `night_fire_play.png`: same gun, muzzle flash lights the street, 3★ response |

(Not verified in this round's play-view logs: shooting a person or car to a stop, and head-shot kills — the logs show `stops: 0`; the path is `damageMul` (range + head multiplier) and the hit counters in `shoot()`, and it was not exercised against a live target here.)

## Police — checked in the play view

| Step | Evidence (log / screenshot) |
|---|---|
| A shot near people calls the police | `r78_police2.out`: real click on Ocean Drive (43 peds near) → `wanted 1`, `calls 1, distCalls 1`; `stars_1.png`: ★☆☆☆☆, "SEARCH AREA 48 m" box, red circle on the minimap, after one real shot at the window |
| Cruiser arrives and officers get out | `r78_police2.out`: `unit_spawned` patrol → `officerOut`: officer (200.9, 43.2) `state: 'deploy'`, weapon `pistol`, car `patrol`; `officer_approach.png` (VCPD cruiser, officer, "VCPD: Freeze!") |
| Officers take cover behind the doors and use weapons | `r78_police4.out`: at 4★ `units 7, maxFoot 8, inCover 7, coverSpots 8, copByWeapon {smg, rifle}`, officers bound forward (`advance`), fire bursts (`copBursts`, `copShots`, `copHits`), `officer_cover.png` (officers out of the cruisers on Washington Ave, "Dispatch, suspect on foot at (130, 19). Send backup!") |
| More units at higher stars | 1★: 1 patrol, 1 officer (pistol). 4★: `cars: [unmarked, roadblock, roadblock, patrol, patrol, unmarked, patrol]`, heli on — `stars_4.png` (★★★★☆), `r78_police4.out` |
| Chase on foot, caught, arrested, penalty | `r78_police2.out`: officer ran up and cuffed (`arrested: true`, d 1.3) → `arrest_cuffs.png` ("VCPD: Hands behind your back.") → BUSTED: wallet $500 → $150 (fine $350), respawn at (7.5, 12), wanted 0 — `after_respawn.png` |
| Hiding: stars drop | `r78_hide.out`: 2★ on foot at the shop; the cruiser stops on Washington Ave; hidden behind the B0 corner: `hiddenFor 1.2 → 2.4 → 4.5`, unit `mode: 'chase' → 'search'` (`searches 1 → 2`), `wanted 2 → 1` ("Wanted level down: 1 star. Stay out of sight.") → `1 → 0` (`wanted: 0, timer: 0`, 7.9 s hidden) |
| Search state | `search_hud.png` ("SEARCH AREA 58 m" + "SEARCHING / STAY OUT OF SIGHT" tag + bar), `star_drop.png` (1★ + "Wanted level down: 1 star"), log: both patrols `mode: 'search'` |
| Chase in cars (grid) | `r78_police4.out` `backup`: units spawned far (unmarked at (122, 79.6), roadblocks at z 85.6) and closed to the junction on the grid; `carNear`: unmarked at (123.9, 37.3) d 37.4, speed 16, `chase` |
| Ramming / boxing in / roadblocks | R78 `postCar` ram + box-in counters in `r78State().police` (`rammed`, `boxins`, `blocks`); the roadblock unit spawns ahead at 3★+ (`roadblockUnits`), `night_weapon_fire.png` shows the "Roadblock ahead" message |

Night: `night_weapon_fire.png`, `night_fire_play.png` (3★, search box, roadblock message).

## Numbers

Before = **v3.56.0** web, after = **v3.57.0** web (R78 adds `crime78.js` + hooks; `city77.js` Low trim applies to Low only). Same harness, script `build/research/sc_r78_perf.cjs` (env `R78_VIEWS=beach_foot,washington R78_SHOTS=0 R78_SAMPLES=1`, chain `build/research/r78_perf_chain.sh`), Electron 45.8.2 + SwiftShader, 1280 × 720, play camera, day 13:00, night 21:36, clear. Numbers are draw calls / triangles of the whole frame (`__game.r21.breakdown().all`, HUD title/district hidden, same as R77).

| Tier | View | Time | Calls before → after | Δ calls | Triangles before → after | Δ tris | R77 blocks visible | R77 block calls |
|---|---|---|---|---|---|---|---|---|
| High | Ocean Drive beach, on foot | 13:00 | 703 → **703** | +0 (±0.0%) | 1.275M → **1.275M** | ±0.0% | 0 → 0 | 0 → 0 |
| High | inland junction, Washington Ave & z=40 | 13:00 | 620 → **615** | -5 (−0.8%) | 0.953M → **0.934M** | −2.0% | 6 → 6 | 50 → 50 |
| High | Ocean Drive beach, on foot | 21:36 | 717 → **717** | +0 (±0.0%) | 1.278M → **1.278M** | ±0.0% | 0 → 0 | 0 → 0 |
| High | inland junction, Washington Ave & z=40 | 21:36 | 629 → **630** | +1 (+0.2%) | 0.921M → **0.923M** | +0.2% | 6 → 6 | 50 → 50 |
| Low | Ocean Drive beach, on foot | 13:00 | 386 → **386** | +0 (±0.0%) | 0.603M → **0.603M** | ±0.0% | 0 → 0 | 0 → 0 |
| Low | inland junction, Washington Ave & z=40 | 13:00 | 531 → **497** | -34 (−6.4%) | 0.769M → **0.746M** | −3.0% | 6 → 3 | 50 → 14 |
| Low | Ocean Drive beach, on foot | 21:36 | 402 → **402** | +0 (±0.0%) | 0.625M → **0.625M** | ±0.0% | 0 → 0 | 0 → 0 |
| Low | inland junction, Washington Ave & z=40 | 21:36 | 529 → **499** | -30 (−5.7%) | 0.667M → **0.655M** | −1.8% | 6 → 3 | 50 → 14 |

Breakdown of the frame at the High and Low spots (calls): `all`, without R21 crowd, without R18 actors, without city peds, without cars (keeps the spawn variance visible):

| Tier | View | Time | all | no crowd | no actors | no city peds | no cars |
|---|---|---|---|---|---|---|---|
| High | Ocean Drive beach, on foot | 13:00 before | 703 / 655 / 605 / 703 / 655 |
| High | Ocean Drive beach, on foot | 13:00 after | 703 / 655 / 605 / 703 / 655 |
| High | inland junction, Washington Ave & z=40 | 13:00 before | 620 / 610 / 570 / 605 / 578 |
| High | inland junction, Washington Ave & z=40 | 13:00 after | 615 / 605 / 565 / 600 / 578 |
| High | Ocean Drive beach, on foot | 21:36 before | 717 / 669 / 619 / 717 / 669 |
| High | Ocean Drive beach, on foot | 21:36 after | 717 / 669 / 619 / 717 / 669 |
| High | inland junction, Washington Ave & z=40 | 21:36 before | 629 / 619 / 577 / 624 / 587 |
| High | inland junction, Washington Ave & z=40 | 21:36 after | 630 / 620 / 578 / 624 / 588 |
| Low | Ocean Drive beach, on foot | 13:00 before | 386 / 372 / 368 / 386 / 374 |
| Low | Ocean Drive beach, on foot | 13:00 after | 386 / 372 / 368 / 386 / 374 |
| Low | inland junction, Washington Ave & z=40 | 13:00 before | 531 / 529 / 529 / 493 / 494 |
| Low | inland junction, Washington Ave & z=40 | 13:00 after | 497 / 495 / 495 / 457 / 460 |
| Low | Ocean Drive beach, on foot | 21:36 before | 402 / 388 / 384 / 402 / 388 |
| Low | Ocean Drive beach, on foot | 21:36 after | 402 / 388 / 384 / 402 / 388 |
| Low | inland junction, Washington Ave & z=40 | 21:36 before | 529 / 527 / 527 / 504 / 498 |
| Low | inland junction, Washington Ave & z=40 | 21:36 after | 499 / 497 / 497 / 468 / 468 |

### Inland Low trim

- Change (`public/city77.js`): Low tier `CAPS_LOW = { renderDist: 100, maxBlocks: 3, merged: trim+metal+leaf+awning, pools: false }` (was `renderDist 118, maxBlocks 6` like High). Per block the trim + metal/leaf/awning materials are merged into one mesh (`r77-<id>-mix`, 4 meshes → 1) and the pools are skipped. High tier untouched; Ocean Drive spots untouched (blocks are hidden on the corridor in both tiers; the Low R77 block calls are 0 at the beach, see the table above).
- R77 recorded figures (`shots/r77/numbers.json`, script `sc_r77_perf.cjs`) for the two inland junctions at **Low**:

| Low inland junction | v3.55.0 (R77 record) | v3.56.0 (R77 record) | R77 delta |
|---|---|---|---|
| Washington & z=40, 13:00 | 406 calls / 0.523M | 484 calls / 0.587M | +78 (+19.2% calls), +12.2% tris |
| Collins & z=40, 13:00 | 387 calls / 0.423M | 445 calls / 0.468M | +58 (+15.0% calls), +10.6% tris |
| Washington & z=40, 21:36 | 464 calls / 0.609M | 529 calls / 0.675M | +65 (+14.0% calls), +10.8% tris |
| Collins & z=40, 21:36 | 408 calls / 0.481M | 482 calls / 0.600M | +74 (+18.1% calls), +24.7% tris |

- This round's same-script re-run of v3.56.0 at Low Washington: 531 calls day / 529 calls night (R77 block calls 50 day / 50 night, 6 blocks visible). After the trim (v3.57.0): **497 calls day / 499 calls night** (R77 block calls 14 / 14, 3 blocks visible) → blocks −36 / −36 calls, frame −34 / −30 calls. Scaled onto the R77 record (v3.56.0 = 484 calls day): estimated **≈ 450 calls** day (R77 limit for +10% over v3.55.0: 447), night ≈ 499 (v3.55.0 night 464).
- Verdict: High tier and both Ocean Drive spots (High and Low) are unchanged — the beach cells are identical to the call, High Washington moves −0.8% / +0.2% (traffic/ped state). At Low Washington the trim is **−34 calls (−6.4%) day, −30 calls (−5.7%) night**; the blocks drop from 50 to 14 calls (6 → 3 blocks, merged, pools off) and 51.9k → 20.3k tris. Against v3.55.0 (R77 record: 406 calls / 0.523M tris day, 464 / 0.609M night) that is about **+10% calls / +8% tris** by day (447 calls is the +10% line) and about **+7.5% calls** at night. Collins at Low (R77 record 445 calls, +15.0%; pre-trim re-run blocks 32 calls for 6 blocks) loses the same 3 blocks and the merge (≈ −23 calls) → about 422 calls (+9%).
- Run conditions: the R78 script measures a slightly heavier scene than the R77 script did at the same spot (its v3.56.0 re-run reads 531 calls at Low Washington where R77 recorded 484), so the v3.55.0 comparison is given as the recorded delta applied to this round's measurement.

## Caps (fixed-size pools, printed by the boot log)

`CAPS` (from `__game.r78.caps`, printed at boot in `r78_launch.out`):

```
{ gunModels: 7, gunPartsPerModel: 12, muzzleFlashMeshes: 1, glassDecals: 8, glassShardsFx: 10, sparksFx: 8, sandPuffsFx: 6, dustFx: 4,
  glassBreakPerShot: 1, impactRayPerShot: 1, bloomMaxDeg: 1.8, footCops: 8, officersPerCar: 2, officerWeapons: 4, copTracerPool: 6,
  copBurstMax: 3, districtNodes: 18, searchCars: 6, roadblockUnits: 2, maxUnits: 9 }
```

- Pools: 1 muzzle-flash mesh (child of the gun, shown 1–2 frames), 4 dust decals, 8 glass decal quads, 10 glass shard burst meshes, 8 spark bursts, 6 sand puffs, 6 cop tracer lines, 8 officer rigs on foot, 9 cars — all created once and recycled by index; per shot: 1 impact ray + 1 glass-break check.
- R77 Low caps (`public/city77.js`): `CAPS_LOW = { renderDist: 100, maxBlocks: 3, corridorHide: true, shadowCastDist: 60, merged: 'trim+metal+leaf+awning', pools: false }`.
- Boot log: `[r78] init {"gunModels":7,...}`.

## Evidence files (`shots/r78`)

- Guns: `weapon_idle.png`, `weapon_aim.png`, `weapon_fire.png` (muzzle flash frame), `side_idle.png`, `side_aim.png`, `side_fire.png`, `side_reload.png`, `reload_mid.png`, `reload_out.png`, `reload_side.png` (magazine out), `impact_closeup.png`, `impact_glass_play.png`, `impact_wall_play.png`, `impact_wall_closeup.png`, `night_weapon_fire.png`, `night_fire_play.png`.
- Police: `stars_1.png`, `officer_approach.png`, `arrest_cuffs.png`, `after_respawn.png`, `police_car_arriving.png` (4★ on foot, cruisers closing down the avenue, R16 "SEARCH AREA 78 m" box), `officer_cover.png`, `stars_4.png`, `search_hud.png`, `star_drop.png`.
- Numbers: `numbers.json` (this round's perf runs, trim, caps), `launch.json` (v3.57.0 sha, served = built, fresh-unzip runs), `build/r77/zipinfo.json` (zip size + sha).
- Logs: `build/logs/r78_*.out`.

## Ship checks (v3.57.0)

- **Zip**: `build/out/ViceHarbor-Windows-x64.zip` **223,331,033 bytes (213.0 MiB)** (R77: 223,306,608 → +24,425 bytes), level 6, limit 225 MB, sha256 `e309da486570c88130a88560e7e53efb0b697fdcac69fe32bba35ebb8187f585` (`build/r77/zipinfo.json`).
- **Download page** https://vice-harbor-75dm0r.freebuff.site/download/ : "Update 78 · v3.57.0", "223,331,033 bytes (213.0 MiB)", "The zip file is 223 MB", "Update 78 highlights" (Update 77 block kept); served `/crime78.js` 200 (70,115 bytes), served `/game.js` `APP_VERSION = '3.57.0'`.
- **Served = built**: the zip downloaded from the site hashes to `e309da48…f585` = the built zip (`build/logs/r78_served_sha.txt`).
- **Fresh unzip** `build/r78/fresh/ViceHarbor-Windows-x64` (from the served zip): `resources/app/web/{crime78,city77,game,sound}.js` byte-identical to `public/`; the Linux Electron runner booted that tree (the Windows `.exe` cannot run on this VM).
- **HIGH** (`build/logs/r78_launch_hi.out`): ready 45 s, menu "Click to play" → click → overlay none, ver 3.57.0, gfx high, `r78: true`, caps printed, errs 0; at Washington Ave & 40th 6 blocks visible (B0 B1 B2 A0 A1 A2); real click at the beach → impact `kind: 'sand'` at (237.5, 0.05, 40.4); console=85 errors=0 exceptions=0 logErrors=0 loadingFailed=0. Shots: `launch_hi_menu.png`, `launch_hi_ingame.png`.
- **LOW** (`build/logs/r78_launch.out`): ready, click, ver 3.57.0, gfx low, `r78: true`, r77 11 blocks, errs 0. Real keys: prompt "Press E: Open the door of NEON THREADS" → E (door open 0.5 → 1) → W walked in (192.65, 155.9, inside `clothes`) → S walked out (193.46, 155.89, inside null). Real click with the p45 → wanted 1 (spread standing 0.537°, bloom 0.126°) → patrol spawned at (118.4, 120) → closed to 25.9 m (speed 6.5, `chase`) → officer out at (123.3, 125) `deploy`, pistol → W held: player ran (142.5, 133.0 → 134.6), officer closed 19.7 → 18.1 m, cruiser 19.6 → 17.3 m, spread while running 0.895–0.955° (move 0.60–0.74°) → hidden behind the block → wanted 0. Stats: calls 1, distCalls 1, maxUnits 1, maxFoot 1, copByWeapon {pistol: 1}; console=108 errors=0 exceptions=0 logErrors=0 loadingFailed=0. Shots: `launch_walk_in.png`, `launch_walk_out.png`, `launch_police_arriving.png`, `launch_chase.png` (the last two were taken from inside a block after the script's teleport, so the R78 evidence shots above are the ones to look at).
- `shots/r78/launch.json` holds the parsed logs of both runs.

## What Amrit must do on Windows

The Windows `.exe` cannot run on this Linux VM, so the packaged app itself was not launched here; the fresh unzip was booted from the served zip's web tree on Linux (the same `resources/app/web` files). On Windows:

1. Download the zip from the download page (Update 78 · v3.57.0); check its SHA-256 against `launch.json` (`served_sha256` = built zip).
2. Unzip, run `ViceHarbor.exe`, start a game, open the in-game version (should read v3.57.0).
3. Smoke test: buy a pistol at the gun shop (or load a save with one), hold Tab to take it, RMB aim (crosshair + arm raise), LMB fire (muzzle flash, casing, camera kick), R reload (mag out/in); shoot a shop window (shards) and a wall (dust hole). Fire near people → stars → cruiser arrives → officers get out and take cover → run and hide behind a building → "SEARCHING", stars fall. Get caught once → BUSTED fine and respawn.
4. Low quality: stand at Washington Ave × 40th (inland junction) — 3 nearest blocks, merged trim — and check the frame cost; Ocean Drive should look the same as Update 77.
