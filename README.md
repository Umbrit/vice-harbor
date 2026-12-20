# Vice Harbor — Windows Desktop App

Update 5 (v1.4.0), "Career and The Crown Job", is the current build.

Download the portable Windows x64 app:

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,397,662 bytes / 208.3 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.4.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: start `ViceHarbor.exe --debug` to keep the performance readout (fps, ms, draw calls, triangles, quality tier) always on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: start `ViceHarbor.exe --benchmark` to run the fixed benchmark route (four city stops at low, medium, high and ultra). Rows print to the console and `ViceHarbor-benchmark.json` is saved to your Documents folder.

No installer is needed. Saves are stored automatically on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 5

- **Career and contacts:** a nine-job story chain. Rico gives the first jobs, Dex Callahan unlocks after the airfield job and Nina Vega after the bounty. Contacts call and text you, jobs open with a briefing cutscene and close with a result beat and pay. From the $500 first drop to The Crown Job.
- **The Crown Job:** the second heist, planned at Nina's board. Three approaches: quiet ($7,500, crack the vault wall with E and keep the alarm quiet), guns ($11,000, two stars from the start) or vehicle ($9,500, ram the shutter open).
- **Side work at any time:** hot deliveries, repo work, taxi fares from the Cab Stand, the Harbor Sprint street race (12 checkpoints, two rivals, $1,000 to win), running bounties for Dex and the chop shop.
- **Phone (P):** contacts, messages, jobs (story, side work, property), map, bank and notifications with a badge.
- **Purchases:** third garage slot ($2,500), two more safehouses (Loft $1,800, Palm Court House $3,600) that become your respawn point, armor plates, a carbine and a marksman rifle at Harbor Arms, and engine, tire, brake and nitrous upgrades at the tuning shop.
- **Frame rate:** auto quality uses a rolling ~2 s average against a 16.6 ms budget, steps down within 3 s and steps back up after 5 stable seconds. Draw calls and triangles were cut at every tier: instanced low-poly benches and bins, a trimmed ambient-occlusion pass, less water geometry, tighter traffic and crowd ranges and a tier budget for the beach crowd.
- **Fix list:** light bars on unmarked and heavy police units, foot officers aim and fire a drawn handgun with a muzzle flash and arrest with a reach-out pose, the helicopter casts a shaped shadow and broken car glass leaves 3D shards.
- **Benchmark:** `ViceHarbor.exe --benchmark`.

## Measured frame cost (benchmark route)

Measured in the build VM (software GL, 1280x720, 6 frames per stop, fresh profile):

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|---:|---:|---:|---|
| low | Downtown street | 300 | 388 | 267,593 | yes (300 / 450,000) |
| low | Central junction | 284 | 420 | 418,106 | yes (300 / 450,000) |
| low | Harbor row | 252 | 322 | 293,748 | yes (300 / 450,000) |
| low | Vice Beach promenade | 99 | 140 | 197,352 | yes (300 / 450,000) |
| medium | Downtown street | 326 | 424 | 492,996 | yes (450 / 700,000) |
| medium | Central junction | 261 | 368 | 460,989 | yes (450 / 700,000) |
| medium | Harbor row | 276 | 361 | 427,093 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 169 | 246 | 305,795 | yes (450 / 700,000) |
| high | Downtown street | 507 | 598 | 757,571 | yes (700 / 1,200,000) |
| high | Central junction | 414 | 515 | 735,249 | yes (700 / 1,200,000) |
| high | Harbor row | 461 | 565 | 772,159 | yes (700 / 1,200,000) |
| high | Vice Beach promenade | 332 | 425 | 650,465 | yes (700 / 1,200,000) |
| ultra | Downtown street | 526 | 605 | 825,494 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 471 | 560 | 991,303 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 549 | 652 | 989,375 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 370 | 446 | 732,345 | yes (1,100 / 2,000,000) |

- **low** (target calls / triangles 300 / 450,000): route average 234 calls and 294,200 triangles; highest stop 300 calls and 418,106 triangles — every stop under target.
- **medium** (target 450 / 700,000): route average 258 calls and 421,718 triangles; highest stop 326 calls and 492,996 triangles — every stop under target.
- **high** (target 700 / 1,200,000): route average 428 calls and 728,861 triangles; highest stop 507 calls and 772,159 triangles — every stop under target.
- **ultra** (target 1,100 / 2,000,000): route average 479 calls and 884,629 triangles; highest stop 549 calls and 991,303 triangles — every stop under target.

These are software-renderer numbers, so frame times are not meaningful for a real PC; draw calls and triangles are what the route measures. On a GPU the benchmark runs 14 frames per stop.

SHA-256 of the zip: `9e38a4f37ae7a563f4984439f1e007751767b66121f41be5274a0c80730a16c4`
