# Vice Harbor — Windows Desktop App

Update 7 (v1.6.0), "Across the Bridge", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,475,002 bytes / 208.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.6.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops — four city stops plus Harbor Bridge and Docks yard — at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 7

- **Vice Docks:** a second district across the water. Container quay with two working gantry cranes lifting boxes off a cargo ship, stacked containers, Quay Cold Store and warehouses, rail yard, oil tanks, weighbridge, fencing, floodlights, dock workers, moving trucks and wet concrete. The far side of the water is culled while you are on the city side.
- **Harbor Bridge and Pier 9 Marina:** a drivable two-lane bridge with railings, lamps, traffic and an overhead sign; marina with boardwalk, finger piers, moored boats you can board and drive, a fuel dock and the Pier 9 Marine boat shop.
- **Docks Airfield and Hills Road:** runway 09/27, hangar, tower, parked plane you can fly (take off, fly, land) and a helicopter; hairpin hill road with guard rails, rock walls, lookouts and a paved summit viewpoint with telescope and flagpole.
- **Six walk-in interiors:** Pier 9 Marine, Quay Diner, The Rusty Anchor bar, Quayside Garage, Harbor Lofts 2B show apartment and the Dockside Warehouse office. Doors open as you walk up, staff and customers are inside, and the front door takes you out again.
- **Stunts, collectibles, secrets:** 12 stunt ramps (+$250 each, +$5,000 for all 12), 20 harbor tokens (+$100 each, +$10,000 at 20/20), 5 hidden packages (+$500 each), 3 secrets (weapon, car, $7,500 cash).
- **Five Vice Docks jobs from Marta Quinn:** The Container Job, Cold Store Blast, Bay Chase, Air Mail, Hills Climb. Start them at Pier 9 or from the phone Jobs tab; they chain into the career screen and pay $6,500–$9,500.
- **Wind and weather:** procedural cloud deck with lit edges and shaded bases; flags and dock clotheslines sway in the wind; lightning lasts about 1.6 s with a second flicker.
- **Map, minimap and phone map** show the whole new district and its shops, marina, airfield and viewpoint.
- **Not fixed/weak:** the boat chase is a short timed marina/quay chase, not a long police pursuit; the far side has fewer pedestrians than the city; clouds are a sky shader layer, not 3D volumes; the low tier's busiest stop reads 288 calls, only 12 under the 300 target.

## Earlier (Update 6, v1.5.0)

Faces and outfits for pedestrians, extra animation and reactions, fuller sound mix with sliders, seven weather states with lightning and wet streets; the map round was not in that update.

## Measured frame cost (benchmark route)

Measured in the build VM with `ViceHarbor.exe --benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4–2.4 fps because there is no GPU; draw calls and triangles are the numbers that matter.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 288 | 362 | 292,262 | yes (300 / 450,000) |
| low | Central junction | 235 | 312 | 283,256 | yes (300 / 450,000) |
| low | Harbor row | 263 | 338 | 274,862 | yes (300 / 450,000) |
| low | Vice Beach promenade | 126 | 173 | 216,652 | yes (300 / 450,000) |
| low | Harbor Bridge | 210 | 265 | 357,216 | yes (300 / 450,000) |
| low | Docks yard | 215 | 269 | 277,467 | yes (300 / 450,000) |
| medium | Downtown street | 332 | 439 | 535,554 | yes (450 / 700,000) |
| medium | Central junction | 246 | 340 | 402,241 | yes (450 / 700,000) |
| medium | Harbor row | 307 | 419 | 601,186 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 199 | 284 | 348,288 | yes (450 / 700,000) |
| medium | Harbor Bridge | 225 | 301 | 375,223 | yes (450 / 700,000) |
| medium | Docks yard | 342 | 471 | 443,915 | yes (450 / 700,000) |
| high | Downtown street | 496 | 587 | 806,619 | yes (700 / 1,200,000) |
| high | Central junction | 407 | 508 | 760,777 | yes (700 / 1,200,000) |
| high | Harbor row | 522 | 643 | 929,433 | yes (700 / 1,200,000) |
| high | Vice Beach promenade | 360 | 458 | 624,027 | yes (700 / 1,200,000) |
| high | Harbor Bridge | 270 | 328 | 503,018 | yes (700 / 1,200,000) |
| high | Docks yard | 419 | 527 | 609,005 | yes (700 / 1,200,000) |
| ultra | Downtown street | 550 | 630 | 899,536 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 510 | 616 | 1,138,063 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 576 | 692 | 1,047,041 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 398 | 482 | 706,000 | yes (1,100 / 2,000,000) |
| ultra | Harbor Bridge | 287 | 335 | 628,555 | yes (1,100 / 2,000,000) |
| ultra | Docks yard | 445 | 529 | 653,751 | yes (1,100 / 2,000,000) |

- **low** (target 300 / 450,000): route average 223 calls, 283,619 triangles; highest stop 288 calls (Downtown street), max frame 362 calls, 357,216 triangles.
- **medium** (target 450 / 700,000): route average 275 calls, 451,067 triangles; highest stop 342 calls (Docks yard), max frame 471 calls, 601,186 triangles.
- **high** (target 700 / 1,200,000): route average 412 calls, 705,479 triangles; highest stop 522 calls (Harbor row), max frame 643 calls, 929,433 triangles.
- **ultra** (target 1,100 / 2,000,000): route average 461 calls, 845,491 triangles; highest stop 576 calls (Harbor row), max frame 692 calls, 1,138,063 triangles.

Every stop at every tier is under target. The low tier tops out at 288 draw calls (target 300) and the high tier at 522 draw calls and 929,433 triangles on its busiest stop (target 700 / 1,200,000).

SHA-256 of the zip: `483c3239e9a229b2af7e92b82d290aaa9267352381e88b2d3f3166a62b0cf0d3`
