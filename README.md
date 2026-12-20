# Vice Harbor - Windows Desktop App

Update 10 (v1.9.0), "Feel and Realism", is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (218,549,321 bytes / 208.4 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v1.9.0

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional: `ViceHarbor.exe --debug` keeps the performance readout (fps, ms, draw calls, triangles, quality tier) on. It can also be switched on in the pause menu (Esc) under Performance overlay.
5. Optional: `ViceHarbor.exe --benchmark` runs the fixed benchmark route (six stops - four city stops plus Harbor Bridge and Docks yard - at low, medium, high and ultra) and saves `ViceHarbor-benchmark.json` to your Documents folder.

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 10 (v1.9.0) - "Feel and Realism"

No new districts and no new story chapters. This round is about how bodies, bullets, cars and light behave.

### Bodies and combat

- **Hit reactions by body part:** head, torso, arm and leg hits each react differently. A head hit is lethal (x4 damage), torso hits are normal, arm hits (x0.45) and leg hits (x0.5) wound and leave the person limping or holding the arm.
- **Ragdolls:** deaths and heavy impacts drop the body into a ragdoll with real weight: the hips carry momentum, the body tumbles, and the limbs flop on springs and settle into a sprawl. Bodies stay down and then fade out.
- **Get-up:** non-lethal knock-downs (the melee hook, a shove slam, a car clip) put the body in the same ragdoll, then the person pushes up and stands again.
- **Officers in a firefight:** foot officers take cover behind stopped cars when the heat is on, crouch and lean out to fire, dodge sideways when you shoot at them, and flinch when hit.
- **Melee:** **Q** throws a three-hit combo (jab, cross, hook; chain the presses within about a second). The hook knocks down. Hold **Z** to block (non-fire damage cut to a fifth, with a block counter). **B** shoves: if there is a wall or a car within reach behind the target, the body slams into it for extra damage.
- **Weapon feel:** recoil kicks the camera and the gun, a muzzle flash lights the scene around you, shell casings eject and stay on the ground, bullet holes stay on walls, cars and the ground, tracers mark each shot, each of the five guns has its own sound and rate of fire, and **R** reloads with the magazine dropping out and a fresh one going in.

### Car damage and driving feel

- **Parts fail one by one:** side hits crumple the panels, glass cracks before it shatters, the bonnet pops and smokes, a tyre blows flat (rim sparks and drag) and at speed a wheel can come off and roll away, and the engine misfires and dies after enough damage.
- **Impacts show:** hitting a person pushes the car and jolts the camera; hitting a lamp pole knocks the pole down and puts out its light.
- **Driving feel:** smoother steering at low speed, weight transfer in turns, tyre smoke on hard cornering, and a handbrake slide that stays controllable.

### Light and look

- **Wet streets:** screen-space reflections on wet roads (the scene, lamps and neon reflect in the rain).
- **Contact shadows** under cars and people.
- **Night lighting:** warm street lamps with pools of light, headlight beams on the road, neon glow on rain.
- **Tone:** a mild filmic tone curve, mild motion blur on fast turns, and less plastic-looking people and props.

### Proved in screenshots (not just code)

- A head-shot ragdoll in mid-fall, shot with a real mouse click.
- A crowded night street in rain with wet reflections and lamp pools.
- A car with a blown tyre, popped bonnet and smoke after a real drive and crash.
- Bullet holes and shell casings after real mouse shots and a real reload.
- A melee hook knockout with the get-up logged afterwards.

### Limits and what is only code-checked

- Glass reflections use the environment map, not true screen-space reflections; the screen-space pass runs on wet streets.
- The Windows exe was not run on Windows: the build machine has no Windows and no Wine. The packaged app payload was checked file by file and run with the Windows launch arguments (`--benchmark`) on Linux Electron instead.
- Ragdolls are a rigid hip body with spring-driven limbs, not a full multi-body physics engine.
- High-tier runs of the story and long free-roam sessions were not repeated; proofs ran at low/medium tier in software GL.

### Performance

- Low tier worst stop 240 draw calls (target under 250); High tier worst stop 396 draw calls (target under 620).

## Earlier (Update 9, v1.8.0) - "The Long Haul"

A three-act crime story with letterboxed, skippable cutscene dialogue, eight story chapters across the city, Harbor Bridge, Vice Docks, the marina and the airfield, a phone STORY page, and a multi-stage finale (drive, boat, plane, ending choice). Update 8 added police chases with boxing cars, roadblocks, spikes, helicopter and foot officers, the VCPD boat, living traffic, storms and lightning, enterable interiors and the Bridge Run, Pilot Shuttle and Night Haul jobs.

## Measured frame cost (benchmark route)

Measured in the build VM with the packaged app and `--benchmark` (software GL, 1280x720, 6 frames per stop, fresh profile). Frame rates in this VM are 0.4-2.5 fps because there is no GPU; draw calls and triangles are the numbers that matter.

| Tier | Stop | Draw calls | Max frame calls | Triangles | Under target |
|---|---|--:|--:|--:|---|
| low | Downtown street | 219 | 308 | 278,735 | yes (250 / 450,000) |
| low | Central junction | 208 | 305 | 297,554 | yes (250 / 450,000) |
| low | Harbor row | 214 | 295 | 290,699 | yes (250 / 450,000) |
| low | Vice Beach promenade | 129 | 176 | 218,142 | yes (250 / 450,000) |
| low | Harbor Bridge | 204 | 258 | 357,121 | yes (250 / 450,000) |
| low | Docks yard | 240 | 309 | 319,258 | yes (250 / 450,000) |
| medium | Downtown street | 329 | 452 | 429,782 | yes (450 / 700,000) |
| medium | Central junction | 266 | 390 | 387,841 | yes (450 / 700,000) |
| medium | Harbor row | 298 | 411 | 476,868 | yes (450 / 700,000) |
| medium | Vice Beach promenade | 202 | 287 | 349,779 | yes (450 / 700,000) |
| medium | Harbor Bridge | 262 | 337 | 440,735 | yes (450 / 700,000) |
| medium | Docks yard | 298 | 396 | 382,147 | yes (450 / 700,000) |
| high | Downtown street | 310 | 395 | 617,128 | yes (620 / 1,200,000) |
| high | Central junction | 284 | 369 | 635,970 | yes (620 / 1,200,000) |
| high | Harbor row | 297 | 378 | 742,164 | yes (620 / 1,200,000) |
| high | Vice Beach promenade | 388 | 491 | 664,185 | yes (620 / 1,200,000) |
| high | Harbor Bridge | 328 | 403 | 660,028 | yes (620 / 1,200,000) |
| high | Docks yard | 396 | 482 | 586,556 | yes (620 / 1,200,000) |
| ultra | Downtown street | 328 | 395 | 757,245 | yes (1,100 / 2,000,000) |
| ultra | Central junction | 354 | 442 | 926,868 | yes (1,100 / 2,000,000) |
| ultra | Harbor row | 394 | 482 | 995,215 | yes (1,100 / 2,000,000) |
| ultra | Vice Beach promenade | 427 | 516 | 759,813 | yes (1,100 / 2,000,000) |
| ultra | Harbor Bridge | 332 | 392 | 735,237 | yes (1,100 / 2,000,000) |
| ultra | Docks yard | 459 | 541 | 695,798 | yes (1,100 / 2,000,000) |

- **low** (target worst stop under 250 calls / 450,000 triangles): route average 202 calls, 293,584 triangles; highest stop 240 calls (Docks yard), max single frame 309 calls, 357,121 triangles - under target.
- **medium** (target worst stop under 450 calls / 700,000 triangles): route average 276 calls, 411,192 triangles; highest stop 329 calls (Downtown street), max single frame 452 calls, 476,868 triangles - under target.
- **high** (target worst stop under 620 calls / 1,200,000 triangles): route average 334 calls, 651,005 triangles; highest stop 396 calls (Docks yard), max single frame 491 calls, 742,164 triangles - under target.
- **ultra** (target worst stop under 1,100 calls / 2,000,000 triangles): route average 382 calls, 811,696 triangles; highest stop 459 calls (Docks yard), max single frame 541 calls, 995,215 triangles - under target.

SHA-256 of the zip: `d3f3d512c2b03a12a7e41be8cf3d79c8aa7a37c5dd2929bc43e46b018040e20d`
