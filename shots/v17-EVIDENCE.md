# Update 13 (v2.2.0) - evidence

Date: 2026-12-20. Build VM: 4 cores, no GPU (software GL), Linux Electron payload. **All gameplay checks in this round ran at the Low tier only.**

## 1. Gameplay video

- File: `shots/shot13-gameplay.mp4` (copy on the download site: `/shot13-gameplay.mp4`) - 2,984,345 bytes (2.9 MiB).
- 1280x720, 504.4 s, MediaRecorder MP4 (avc1), variable frame rate: 761 pushed frames over 520.9 s wall time, median gap 814 ms, 1.51 pushed frames per second of video, 1.46 per second of wall time, 9,941 grabbed frames (9,180 unchanged, skipped). Captured with `build/xgrab` + `build/research/vidcap.cjs` (real window grabs of the running Electron window).
- Scenario: `build/research/sc_r12_video.cjs` (low tier, real key and mouse events through CDP). Checkpoint log: `build/logs/r12_video.out`.
- Debug helpers used for the take: `r10.give("smg")`, `setWanted(3)` (chase) and `setWanted(0)` (after the shoot-out and after leaving the shop), `setCam(yaw, pitch)`, `holdCam`, `setTime(10.6)`, `setWeather("clear")`, `setHealth(100)` (setup and during the shoot-out), `teleport` at setup to the sidewalk outside Apartment 4B (4.6, 39.4), `r10.spawn("merit", 1.5, 40.4, 0)`, `bringCar` once (car to the kerb by the shop door after the robbery), `warpCar` twice (turn round to face south; 26 m south when the car was stuck at the roadblock), `r8.say([...])` for the three Quiet Money lines. Real key and mouse input for everything else: A/W walking, F enter/exit, W driving, Tab + 2 weapon wheel, right/left mouse aim and fire, R reload, W into the shop door, left-click to start the robbery, S to walk out, Space to advance each dialogue line.

## 2. Proof screenshots (opened and read)

| Shot | Shows | Seen |
|---|---|---|
| shots/r12_title.png | Title card "VICE HARBOR / UPDATE 13 / A NEW DAY ON THE COAST" over the loading world | read |
| shots/r12_dlg_ots.png | Dialogue over-the-shoulder shot: camera behind the hero looking at Marta at the roadside | read |
| shots/r12_dlg_two.png | Dialogue two-shot: hero and Marta from the side | read |
| shots/r12_hero_talk_a.png | Dolly shot while the hero speaks (YOU line on screen): Marta in the foreground, hero facing camera in the tan coat, jaw open | read |
| shots/r12_face_closeup.png | Hero face close-up: eyes with eyelids and brows, nose, ears, lips, chin beard | read |
| shots/r12_hands_closeup.png | Hero in the aim pose: both hands with fingers on the weapon, face and tan coat shoulder | read |
| shots/r12_coat_run.png | Hero running in the tan coat seen from behind (Walk+Run blend) | read |
| shots/r12_boat_wake_b.png / r12_boat_wake_c.png | Jetmax boat in the bay with bow foam and a white wake trail behind it (r12_boat_wake_c: wide view over blue water) | read |
| shots/r12_sunrise.png | Sunrise over the sea: pale warm horizon band | read |
| shots/r12_sunset_b.png | Sunset at 18:05: pink, violet and amber horizon ramp | read |
| shots/r12_night_sky.png | Night sky: dense stars, two layers, milky band | read |
| shots/r12_int_shop.png | Interior Harbor Spirits with the draw-call overlay: 50 calls | read |
| shots/r12_int_bar.png | Interior Rusty Anchor with people and overlay: 75 calls | read |
| shots/r12_int_club.png | Interior Club Neon with overlay: 75 calls | read |
| shots/r12_water_glint.png | Calm sea with the sun in frame (glint was tuned after this shot; not re-read) | read |

## 3. Benchmark (`--benchmark`, packaged Linux payload, fresh profile)

- JSON: `build/research/r12_bench_final.json` (from `build/bench-cli-home/ViceHarbor-benchmark.json`), log `build/logs/bench_r12.out`, version 2.2.0, 2026-12-20T23:00:28.643Z.
- Budget: outside stops - Low < 250, Medium < 450, High < 620, Ultra < 1100 draw calls; interiors - every room < 200 draw calls on every tier.

### Outside stops

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under budget |
|---|---|--:|--:|--:|---|
| low | Downtown street | 221 | 305 | 318,544 | yes (under 250) |
| low | Central junction | 201 | 295 | 320,970 | yes (under 250) |
| low | Harbor row | 220 | 300 | 451,713 | yes (under 250) |
| low | Vice Beach promenade | 145 | 195 | 293,223 | yes (under 250) |
| low | Harbor Bridge | 223 | 278 | 478,515 | yes (under 250) |
| low | Docks yard | 246 | 311 | 360,155 | yes (under 250) |
| medium | Downtown street | 343 | 451 | 550,638 | yes (under 450) |
| medium | Central junction | 290 | 409 | 573,498 | yes (under 450) |
| medium | Harbor row | 352 | 476 | 632,734 | yes (under 450) |
| medium | Vice Beach promenade | 218 | 303 | 424,535 | yes (under 450) |
| medium | Harbor Bridge | 262 | 343 | 502,669 | yes (under 450) |
| medium | Docks yard | 310 | 409 | 434,262 | yes (under 450) |
| high | Downtown street | 334 | 412 | 686,216 | yes (under 620) |
| high | Central junction | 319 | 408 | 786,647 | yes (under 620) |
| high | Harbor row | 293 | 362 | 619,180 | yes (under 620) |
| high | Vice Beach promenade | 402 | 504 | 735,226 | yes (under 620) |
| high | Harbor Bridge | 317 | 390 | 714,166 | yes (under 620) |
| high | Docks yard | 398 | 482 | 644,224 | yes (under 620) |
| ultra | Downtown street | 430 | 516 | 1,019,675 | yes (under 1100) |
| ultra | Central junction | 389 | 474 | 1,064,711 | yes (under 1100) |
| ultra | Harbor row | 400 | 478 | 1,001,330 | yes (under 1100) |
| ultra | Vice Beach promenade | 440 | 527 | 821,490 | yes (under 1100) |
| ultra | Harbor Bridge | 332 | 408 | 732,018 | yes (under 1100) |
| ultra | Docks yard | 498 | 593 | 810,329 | yes (under 1100) |

- **low** outside (budget: worst stop under 250 draw calls): route average 209; worst stop 246 (Docks yard); max single frame 311. Interiors (budget: worst under 200): 20 rooms, worst 75 (Int. Club Neon), average 55, max single frame 75.
- **medium** outside (budget: worst stop under 450 draw calls): route average 296; worst stop 352 (Harbor row); max single frame 476. Interiors (budget: worst under 200): 20 rooms, worst 89 (Int. Club Neon), average 69, max single frame 89.
- **high** outside (budget: worst stop under 620 draw calls): route average 344; worst stop 402 (Vice Beach promenade); max single frame 504. Interiors (budget: worst under 200): 20 rooms, worst 93 (Int. Club Neon), average 73, max single frame 93.
- **ultra** outside (budget: worst stop under 1,100 draw calls): route average 415; worst stop 498 (Docks yard); max single frame 593. Interiors (budget: worst under 200): 20 rooms, worst 93 (Int. Club Neon), average 73, max single frame 93.

### Interiors (20 rooms)

| Interior | Low | Medium | High | Ultra | Budget |
|---|---:|--:|--:|--:|---|
| Int. Apartment 4B | 55 | 69 | 73 | 73 | under 200 |
| Int. Harbor Arms | 46 | 60 | 64 | 64 | under 200 |
| Int. Threads | 42 | 56 | 60 | 60 | under 200 |
| Int. Club Neon | 75 | 89 | 93 | 93 | under 200 |
| Int. Harbor Bank | 50 | 64 | 68 | 68 | under 200 |
| Int. Pier 9 Marine | 59 | 73 | 77 | 77 | under 200 |
| Int. Quay Diner | 47 | 61 | 65 | 65 | under 200 |
| Int. Rusty Anchor | 75 | 89 | 93 | 93 | under 200 |
| Int. Quayside Garage | 55 | 69 | 73 | 73 | under 200 |
| Int. Warehouse Office | 59 | 73 | 77 | 77 | under 200 |
| Int. Harbor Lofts 2B | 70 | 84 | 88 | 88 | under 200 |
| Int. Palm & Thread | 52 | 66 | 70 | 70 | under 200 |
| Int. Clipper & Co | 53 | 67 | 71 | 71 | under 200 |
| Int. Quick-Stop 24/7 | 53 | 67 | 71 | 71 | under 200 |
| Int. Harbor Spirits | 50 | 64 | 68 | 68 | under 200 |
| Int. Buoy Burgers | 54 | 68 | 72 | 72 | under 200 |
| Int. Bay Pawn & Loan | 50 | 64 | 68 | 68 | under 200 |
| Int. Tidewater Fuel | 50 | 64 | 68 | 68 | under 200 |
| Int. Kings Corner | 51 | 65 | 69 | 69 | under 200 |
| Int. Vipers Wine | 51 | 65 | 69 | 69 | under 200 |

### What changed for the numbers

- `interiors.js`: static direct-child meshes of every room merged per material (`mergeRoomStatic`). Before: 133-229 calls per room. After: 42-75 calls.
- `game.js`: roof, roof-detail and roof-tank 80 m chunks merged into one mesh per material; low-tier rigged-pedestrian range 22 m -> 15 m (one-call impostor beyond); low-tier pose/dress budget unchanged otherwise.
- `round12.js`: coats and skirts show within 15 m of the camera (was 26 m in the first build of this round).
- `round7.js`: low-tier far-side resident range 20 m -> 12 m and rig LOD 22 m -> 12 m. `round6.js`: low-tier dock worker range 24 m -> 14 m.

## 4. Checked in code and logs only, or not done

- High-tier playthrough: not run this round (the previous round also did not complete it). Only the benchmark ran at Medium, High and Ultra.
- Windows exe: not run on Windows (no Windows, no Wine). The payload was inspected file by file and run with Linux Electron.
- The video runs at about 1.2-2 fps (software GL); the capture is variable-frame-rate and every frame is a real grab of the game window.
- Cloth sway, dolly motion and the loading splash fade were verified in stills and code, not watched in real time on a GPU.
- Audio: not reviewed; no audio code changed.
- Hero coat front panels and the running coat silhouette are the weakest visuals in the stills (flat front panels, slightly cape-like from behind). In the over-the-shoulder dialogue shot the coat is mostly hidden behind the hero back and arm.
- The take had to be restarted several times; the runner restarted once at 23:57 UTC and killed a take in progress. The delivered file is take 8 (saved 00:06 UTC).
