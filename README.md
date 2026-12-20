# Vice Harbor - Windows Desktop App

Update 11 (v2.0.0), "Arsenal", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,576,045 bytes / 208.5 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.0.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops - four city stops plus Harbor Bridge and Docks yard - at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 11 (v2.0.0) - "Arsenal"

No new districts and no new story chapters. This round adds a real weapon roster, a real vehicle garage, and closes the list of items that were only code-checked in Update 10.

### Weapons and tools

- **Nine entries, each with its own model silhouette, sound, fire rate, recoil, magazine, damage and reload:** Harbor P9 (starter), Harbor .45, Whisper .22 Silenced, Stinger SMG (full auto), Tidewater Pump Shotgun (8 pellets), Harbor Rifle (full auto), Longshore Sniper (95 damage, 4x scope on right click), Grenades (thrown, 3 per pack) and the Ball Bat (melee swing that knocks a body off its feet).
- **Weapon wheel:** hold **Tab**, move the mouse to a slot, release **Tab** to equip. It pauses fire while open.
- **Suppressor noise:** each weapon has its own noise radius. The silenced pistol (5 m) does not alert people 40 m away; the shotgun (58 m) does. Logged in the probe: silenced shot with 18 people within 40 m, 0 alerted; shotgun with 19 people within 40 m, 19 alerted.
- **Gun shop in the city:** the Harbor Arms counter now sells the whole roster (plus ammo and armor) with each weapon's damage, magazine and noise.
- **Grenades:** a real throw arc, bounces off the ground, cars and walls, a blast light, fireball and a rising smoke cloud, then a push on nearby bodies (ragdoll launch) and cars (damage and shove).
- **Pickups:** 12 pickups sit in the world (bat, grenades, shotgun, silenced pistol, SMG, rifle, sniper, armor, ammo) and are collected by walking over them.

### Vehicles

- **44 vehicle types:** 8 sports, 9 sedans, 5 vans, 6 trucks, 3 buses, 6 bikes, 4 boats, 3 planes. Each entry has its own weight, top speed, grip, handling and braking, and the showroom lists them. Vans and buses use new body shapes built for this round.
- **Bikes:** lean with steering into a turn (more at speed) and fall over when hit hard, throwing the rider.
- **Trucks and buses:** heavy and slow to stop (brake feel per class).
- **Bayview Motors:** a showroom at the garage. Walk up, press **E**, click **Buy**. The car is delivered outside and kept in your save (cash first, then bank). Tuning still works on any car.
- **Parked variety:** parked cars now vary in model, colour, wear and lights on or off (21 of the parked cars were changed on load in the test run: 13 worn, 7 dark).

### True screen-space reflections on glass and car paint

- A mask pass tags storefront glass and car paint and a screen-space ray march reflects the real scene in them. This replaces the old environment-map look on shop glass.
- Shown as an A/B pair at night in rain (same frame, pass on and off) and a daytime shot. Measured pixel change between the pair: 39.5% of pixels in the right storefront glass, 30.2% in the left storefront glass, 16.1% on the near car body, against 6.7% in the sky control region (rain).
- Limit: occlusion uses the glass/paint mask depth, not a full scene-depth test, so a reflection can show an object that sits behind a nearer wall.

### Closed the code-only list (screenshots opened and read)

- **Shove slam:** B shoved a staged pedestrian into the shop wall; the message "Slammed into the wall!" showed and the body fell against the wall (ragdoll hip stopped 0.80 m from the wall face).
- **Glass:** real crashes on the low tier; cracked windscreen (after a real hit plus a debug damage top-up to 27 to cross the 26 crack threshold), then a second real high-speed crash shattered it. Two photo-framed shots.
- **Lamp pole:** real drive into a pole; "Lamp post knocked down!" and the pole lies across the sidewalk with its lamp head flat. A night shot shows the same pole dark while other lamps glow.
- **Limp:** pistol shot placed on the upper leg (ray error 0.02 m); the person limped and fled (limp timer 2.4 s, 33 hp left).
- **Engine death:** real drive to 17.3 m/s, then debug damage to 100 (death threshold); engine dead, speed fell 17.3 - 4.8 - 1.5 - 0.8 - 0.4 - 0.2 - 0.1 with W held down, bonnet smoke at 9 km/h and then stopped.
- **Car pushes a pedestrian:** real drive into a staged pedestrian. Found and fixed a real bug: the game killed the person before calling the R9 hook, and the hook skipped dead people, so no ragdoll launched. Now the body ragdolls and is thrown clear.
- **Grenade blast:** real left click on a thrown grenade; four people were launched and the shots show them airborne, then landed, then a grey smoke cloud.
- **Ragdoll walls:** ragdolls now push out of wall colliders and car boxes; in the slam test the hip stopped 0.80 m from the wall face, max point penetration before push-out 0.087 m.

### Audio evidence

- Every new gun (silenced, shotgun, carbine, marksman), the bat swing and bat hit, the grenade throw, bounces and blast, and the start of all 8 vehicle classes were fired by the real in-game trigger (real clicks and real F key) and printed a mixer trigger line.
- 17 offline mixdowns, peak levels: silenced 0.28, shotgun 0.66, rifle 0.77, sniper 0.78, bat swing 0.14, bat hit 0.33, grenade throw 0.10, bounce 0.10, blast 0.85, vehicle starts 0.33-0.49. Highest 0.85 (-1.4 dB), 0 clipped samples. The rifle and sniper got trim factors so peaks stay under 0 dB.

### Limits and what is only code-checked

- The Windows exe was not run on Windows: the build machine has no Windows and no Wine. The packaged app payload was checked file by file and run with the Windows launch arguments (`--benchmark`) on Linux Electron instead.
- SSR occlusion limit above. Reflections are screen space: what is off screen is not reflected.
- Vehicle handling for all 44 types was checked from their spec table and a sample of models; not every one of the 44 was driven for a screenshot.
- High-tier runs of the story and long free-roam sessions were not repeated; proofs ran at low/medium tier in software GL.

### Performance

- Low tier worst stop 241 draw calls (target under 250); High tier worst stop 413 draw calls (target under 620). Draw calls include the new reflection mask pass.

## Earlier (Update 10, v1.9.0) - "Feel and Realism"

Hit reactions by body part, ragdolls with flopping limbs, a get-up after non-lethal knock-downs, officers taking cover and dodging, a three-hit melee combo with block and shove, weapon recoil, muzzle flash, shell casings, bullet holes and tracers, car panel damage, cracking glass, bonnet pop, flat and lost wheels, engine misfire and death, wet-street reflections, contact shadows, night lamp pools, headlight beams and a mild filmic grade.

## Earlier (Update 9, v1.8.0) - "The Long Haul"

A three-act crime story with letterboxed, skippable cutscene dialogue, eight story chapters across the city, Harbor Bridge, Vice Docks, the marina and the airfield, a phone STORY page, and a multi-stage finale (drive, boat, plane, ending choice).

## Measured frame cost (benchmark route)

Measured in the build VM with the packaged app and `--benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4-2.5 fps because there is no GPU; draw calls and triangles are the numbers that matter.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 233 | 321 | 281,482 | yes (250 / 450,000) |
| low | Central junction | 224 | 343 | 364,558 | yes (250 / 450,000) |
| low | Harbor row | 226 | 315 | 329,940 | yes (250 / 450,000) |
| low | Vice Beach promenade | 134 | 181 | 239,035 | yes (250 / 450,000) |
| low | Harbor Bridge | 204 | 257 | 349,141 | yes (250 / 450,000) |
| low | Docks yard | 241 | 310 | 320,147 | yes (250 / 450,000) |
| medium | Downtown street | 352 | 473 | 428,483 | yes (450 / 700,000) |
| medium | Central junction | 322 | 453 | 585,378 | yes (450 / 700,000) |
| medium | Harbor row | 329 | 448 | 558,764 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 207 | 292 | 370,672 | yes (450 / 700,000) |
| medium | Harbor Bridge | 247 | 319 | 467,894 | yes (450 / 700,000) |
| medium | Docks yard | 296 | 393 | 394,132 | yes (450 / 700,000) |
| high | Downtown street | 314 | 393 | 614,813 | yes (620 / 1,200,000) |
| high | Central junction | 310 | 402 | 769,824 | yes (620 / 1,200,000) |
| high | Harbor row | 301 | 379 | 753,252 | yes (620 / 1,200,000) |
| high | Vice Beach promenade | 394 | 498 | 693,512 | yes (620 / 1,200,000) |
| high | Harbor Bridge | 314 | 382 | 714,083 | yes (620 / 1,200,000) |
| high | Docks yard | 413 | 505 | 628,079 | yes (620 / 1,200,000) |
| ultra | Downtown street | 367 | 437 | 1,059,462 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 365 | 453 | 1,121,856 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 397 | 477 | 1,030,203 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 432 | 519 | 773,206 | yes (1,100 / 2,000,000) |
| ultra | Harbor Bridge | 349 | 408 | 788,764 | yes (1,100 / 2,000,000) |
| ultra | Docks yard | 463 | 545 | 716,799 | yes (1,100 / 2,000,000) |

- **low** (target worst stop under 250 calls / 450,000 triangles): route average 210 calls, 314,050 triangles; highest stop 241 calls (Docks yard), max single frame 343 calls, 364,558 triangles - under target.
- **medium** (target worst stop under 450 calls / 700,000 triangles): route average 292 calls, 467,554 triangles; highest stop 352 calls (Downtown street), max single frame 473 calls, 585,378 triangles - under target.
- **high** (target worst stop under 620 calls / 1,200,000 triangles): route average 341 calls, 695,594 triangles; highest stop 413 calls (Docks yard), max single frame 505 calls, 769,824 triangles - under target.
- **ultra** (target worst stop under 1,100 calls / 2,000,000 triangles): route average 396 calls, 915,048 triangles; highest stop 463 calls (Docks yard), max single frame 545 calls, 1,121,856 triangles - under target.

SHA-256 of the zip: `86a1d67e32782d64ccdb64d515cea4d130bd4867f1b5800853bb5cadc7b40067`
