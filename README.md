# Vice Harbor — Windows Desktop App

Update 6 (v1.5.0), "Life in Motion", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,426,698 bytes / 208.3 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.5.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (four city stops at low, medium, high and ultra). Rows print to the console and `ViceHarbor-benchmark.json` is saved to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 6

- **People:** 3D faces (skin, hair, beard, glasses, makeup, age lines, hats where the model has no built-in headwear), varied height and build, outfits by district (office, harbor hi-vis, beach, joggers, gang, elders). New motion: walk-to-run blends, rain hurry, turn lean, crouch, knock-down and get-up, **Q** punch, timed reload, aim, sit, lean, phone, hands up, filming, flinch, and a crowd ring that cheers, claps, films or calls the police around a fight or an arrest. The VCPD arrest now cuffs you, walks you to the cruiser, opens the door and loads you in before BUSTED.
- **Sound:** master, music, effects and dialogue sliders in the pause menu (Esc), saved on your PC. Loops for traffic, nearest engine, crowd chatter, wind, waves, rain (outside and on the roof), tyres and distant siren; one-shots for gunshots with echo, footsteps by surface, doors, horns, gulls and thunder. Cars and interiors muffle the world; the driver door (G) opens it again. Radio gains a DJ voice and station jingles. Varying music bed: calm, tense when wanted, a chase layer, job stingers.
- **Weather and time:** clear, cloudy, overcast, rain, storm (lightning, thunder, screen flash), fog, haze. Rain gives wet streets, puddles, tyre spray, lens drops, first-person wipers (V) and umbrellas. Palm crowns sway in the wind. Traffic density follows the clock.
- **Not in this update:** new map content (second docks district, marina, airfield, hills road, enterable shops, diner, bar, garage, apartment, stunt jumps, collectibles, secrets) was not built.

## Earlier (Update 5, v1.4.0)

Career and contacts (nine-job story chain from Rico to The Crown Job), phone (P), side work (hot deliveries, repo, taxi, Harbor Sprint race, bounties), three heist approaches, purchases (garage slot, two safehouses, Harbor Arms guns, tuning upgrades) and auto quality.

## Measured frame cost (benchmark route)

Measured in the build VM (software GL, 1280x720, 6 frames per stop, fresh profile):

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 294 | 390 | 275,044 | yes (300 / 450,000) |
| low | Central junction | 214 | 295 | 287,132 | yes (300 / 450,000) |
| low | Harbor row | 262 | 336 | 314,204 | yes (300 / 450,000) |
| low | Vice Beach promenade | 99 | 140 | 197,698 | yes (300 / 450,000) |
| medium | Downtown street | 315 | 414 | 499,423 | yes (450 / 700,000) |
| medium | Central junction | 255 | 356 | 416,934 | yes (450 / 700,000) |
| medium | Harbor row | 283 | 375 | 449,152 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 169 | 246 | 306,140 | yes (450 / 700,000) |
| high | Downtown street | 478 | 563 | 749,389 | yes (700 / 1,200,000) |
| high | Central junction | 471 | 600 | 794,503 | yes (700 / 1,200,000) |
| high | Harbor row | 457 | 562 | 745,224 | yes (700 / 1,200,000) |
| high | Vice Beach promenade | 332 | 425 | 651,155 | yes (700 / 1,200,000) |
| ultra | Downtown street | 534 | 614 | 975,599 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 493 | 596 | 1,017,522 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 579 | 703 | 984,915 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 370 | 446 | 733,085 | yes (1,100 / 2,000,000) |

- **low** (target 300 / 450,000): route average 217 calls, 268,520 triangles; highest stop 294 calls, 314,204 triangles.
- **medium** (target 450 / 700,000): route average 256 calls, 417,912 triangles; highest stop 315 calls, 499,423 triangles.
- **high** (target 700 / 1,200,000): route average 435 calls, 735,068 triangles; highest stop 478 calls, 794,503 triangles (max frame 600 calls).
- **ultra** (target 1,100 / 2,000,000): route average 494 calls, 927,780 triangles; highest stop 579 calls, 1,017,522 triangles.

Every stop at every tier is under target. These are software-renderer numbers, so frame times are not meaningful for a real PC; draw calls and triangles are what the route measures. On a GPU the benchmark runs 14 frames per stop.

SHA-256 of the zip: `ad4a33fd029c978c5662d5142aff6f2b3e47df7aec1bb212fb948804584dfc5d`
