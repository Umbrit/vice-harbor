# Vice Harbor - Windows Desktop App

Update 8 (v1.7.0), "Depth", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,503,155 bytes / 208.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.7.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops - four city stops plus Harbor Bridge and Docks yard - at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 8 (no new district - depth only)

- **Chases that last:** police pursuits run for minutes across the whole map. Patrol cars box you in and hold junctions, roadblocks park across the road ahead on your route (52-118 m ahead), tyre spikes are laid on your route and cut your speed and steering, a helicopter follows the road network with its light on you, officers get out and chase on foot, and units that lose line of sight switch to a widening circle search and then lose interest. Police use the Harbor Bridge, docks, Dockside Way, Quay Road, North Road and Hills Road as well as the city grid. On the water a VCPD boat chases you with lights and siren.
- **Boat chase job (multi-stage):** ram the runner -> grab the duffel -> three quay checkpoints while the VCPD boat hunts you -> shake it and dock at the Pier 9 fuel dock.
- **Traffic:** lane changes with blinking indicators, overtaking slower cars, braking for each other and for you, honking when blocked, queueing at lights, pulling over for police lights and sirens, and damage: the first hit stalls a car for several seconds, a second hit wrecks it. Traffic also runs on the Harbor Bridge, Dockside Way, Quay Road, North Road and Hills Road.
- **Busier far side and reactions:** 20 scheduled dock visitors (same faces, morning/day/evening/night shifts, they walk to their next spot when close) plus 8 far-side moving vehicles. People react to gunfire, fights, crashes and police from up to about 50 m: run, take cover, film, call VCPD (a witness call adds a wanted star), then return to normal.
- **Clouds, storm and lightning:** two-layer moving cloud deck (low cumulus with lit edges and shaded bodies, faster high cirrus), a drifting cloud-shadow map over the ground, a staged storm build-up (darkening -> wind rising -> rain arriving -> storm peak, about 12 s) that clears again (about 8 s), and lightning that lights the whole scene (sky exposure, hemisphere, sun, fill and exposure).
- **Interiors and jobs:** all six interiors can be left by walking to the door (Harbor Lofts 2B sofa moved out of the door path). Cold Store raid (walk to the crates, drive to Dex) was finished end to end. Air Mail (fly to Mango Grove, drop, fly back to Docks runway): the drop-and-finish loop was checked in code only and has not been flown end to end yet (takeoff, climb and landing at the airfield were tested in Round 6). The airfield hangar marker moved onto the apron in front of the open bay (it was inside the hangar collider). Three new Marta Quinn jobs that cross the Harbor Bridge: Bridge Run ($4,500), Pilot Shuttle ($5,000) and Night Haul ($5,500).
- **Performance:** Low tier worst stop 241 draw calls (was 288, target under 250); High tier worst stop 390 draw calls (was 522, target under 620); the 898-call Quay Road high angle is fixed.
- Quay Road high camera angle (x=352, z=116, yaw 0.9, the city skyline across the bay): **551 draw calls on average** (was 898 in Round 6, target under 620). The count alternates with the shadow-map cadence: 493-508 calls on normal frames and 634-650 on the every-third-frame shadow refresh. The city is merged into 17 skyline meshes (one per material, from 169 chunks) at high and ultra, which is what removed about 340 draws here. Auto tier steps down (high -> medium -> low) when frame time stays over budget and steps back up when there is headroom.
- **Audio mixdowns (offline render, nobody has listened on speakers):**

| Sound | Peak | Peak level | RMS | Duration | Clipped samples | State |
|---|--:|--:|--:|--:|--:|---|
| siren | 0.7936 | -2.01 dBFS | -10.57 dB | 2.40 s | 0 | ok |
| police boat | 0.6865 | -3.27 dBFS | -10.17 dB | 2.40 s | 0 | ok |
| crowd panic | 0.3572 | -8.94 dBFS | -25.70 dB | 2.40 s | 0 | ok |
| thunder | 0.5605 | -5.03 dBFS | -25.42 dB | 4.00 s | 0 | ok |
| car horn | 0.2828 | -10.97 dBFS | -23.27 dB | 1.20 s | 0 | ok |

## Earlier (Update 7, v1.6.0)

Vice Docks across the water: container quay, cranes, rail yard, tanks, Harbor Bridge, Pier 9 Marina, Docks Airfield, Hills Road and summit viewpoint, six walk-in interiors, 12 stunt ramps, collectibles and the five original Vice Docks jobs.

## Measured frame cost (benchmark route)

Measured in the build VM with `ViceHarbor.exe --benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4-2.4 fps because there is no GPU; draw calls and triangles are the numbers that matter.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 199 | 269 | 288,955 | yes (250 / 450,000) |
| low | Central junction | 172 | 246 | 289,364 | yes (250 / 450,000) |
| low | Harbor row | 189 | 253 | 262,855 | yes (250 / 450,000) |
| low | Vice Beach promenade | 125 | 172 | 217,897 | yes (250 / 450,000) |
| low | Harbor Bridge | 204 | 257 | 356,765 | yes (250 / 450,000) |
| low | Docks yard | 241 | 312 | 318,923 | yes (250 / 450,000) |
| medium | Downtown street | 299 | 402 | 431,268 | yes (450 / 700,000) |
| medium | Central junction | 238 | 341 | 591,259 | yes (450 / 700,000) |
| medium | Harbor row | 300 | 415 | 456,585 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 198 | 283 | 349,534 | yes (450 / 700,000) |
| medium | Harbor Bridge | 240 | 310 | 443,507 | yes (450 / 700,000) |
| medium | Docks yard | 292 | 385 | 377,487 | yes (450 / 700,000) |
| high | Downtown street | 277 | 342 | 642,682 | yes (620 / 1,200,000) |
| high | Central junction | 240 | 308 | 697,164 | yes (620 / 1,200,000) |
| high | Harbor row | 252 | 312 | 647,443 | yes (620 / 1,200,000) |
| high | Vice Beach promenade | 381 | 484 | 663,696 | yes (620 / 1,200,000) |
| high | Harbor Bridge | 292 | 356 | 571,440 | yes (620 / 1,200,000) |
| high | Docks yard | 390 | 476 | 592,604 | yes (620 / 1,200,000) |
| ultra | Downtown street | 325 | 392 | 931,587 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 300 | 369 | 937,814 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 382 | 461 | 1,122,336 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 419 | 506 | 749,960 | yes (1,100 / 2,000,000) |
| ultra | Harbor Bridge | 312 | 366 | 739,919 | yes (1,100 / 2,000,000) |
| ultra | Docks yard | 412 | 479 | 630,363 | yes (1,100 / 2,000,000) |

- **low** (target worst stop under 250 calls / 450,000 triangles): route average 188 calls, 289,126 triangles; highest stop 241 calls (Docks yard), max single frame 312 calls, 356,765 triangles - under target.
- **medium** (target worst stop under 450 calls / 700,000 triangles): route average 261 calls, 441,606 triangles; highest stop 300 calls (Harbor row), max single frame 415 calls, 591,259 triangles - under target.
- **high** (target worst stop under 620 calls / 1,200,000 triangles): route average 305 calls, 635,838 triangles; highest stop 390 calls (Docks yard), max single frame 484 calls, 697,164 triangles - under target.
- **ultra** (target worst stop under 1,100 calls / 2,000,000 triangles): route average 358 calls, 851,996 triangles; highest stop 419 calls (Vice Beach promenade), max single frame 506 calls, 1,122,336 triangles - under target.

- Quay Road high camera angle (x=352, z=116, yaw 0.9, the city skyline across the bay): **551 draw calls on average** (was 898 in Round 6, target under 620). The count alternates with the shadow-map cadence: 493-508 calls on normal frames and 634-650 on the every-third-frame shadow refresh. The city is merged into 17 skyline meshes (one per material, from 169 chunks) at high and ultra, which is what removed about 340 draws here.

SHA-256 of the zip: `7658c3b929669ba5eb0f936e3f74fa409a71fa006231f42314b8909476432d16`
