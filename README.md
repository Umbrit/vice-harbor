# Vice Harbor - Windows Desktop App

Update 19 (v2.8.0), "Reference match" (a rebuilt GTA 6 Ocean Drive frontage on Vice Beach, a reference-match shot mode, a teal-orange colour grade with a graphics toggle and a golden-hour light rig), is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,444,137 bytes / 209.3 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `dfebc3a748c2dfce416c0d712c782da9b89b1aff4280413a0d8a3ee714bf89c0`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.8.0
- **Evidence file (numbered proofs + pictures):** shots/v23-EVIDENCE.md

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional flags: `ViceHarbor.exe --report`, `--debug`, `--benchmark` (same as earlier builds).

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 19 (v2.8.0) - "Reference match"

- **Reference match mode (debug):** six fixed presets (`ref_a`, `ref_b`, `beach_day`, `beach_sunset`, `beach_night`, `beach_guard`). A preset fixes camera position, angle, field of view, time of day, weather, graphics tier and colour grade, hides the HUD, resets the fixed actors, renders at 1280x720 and saves a PNG to Documents. Two calls of `ref_b` in one run gave the same camera, time and counts, and a mean pixel difference of 1.6 of 255 (film grain seed). Start with `ViceHarbor.exe --debug`; the API is `__game.r18.refShot('ref_b')`.
- **Ocean Drive frontage:** six art-deco hotels in a row (STARLITE, CORAL SANDS, OCEAN VIEW, DIXON, FLAMINGO, BAYSHORE) with mullioned windows, glass lobbies, teal skirting, canopy neon, a horizontal neon sign, a vertical blade sign and a rooftop sign on OCEAN VIEW; four glass condo towers behind; 24 palms; street lamps, planters, bins, benches, cafe tables, parking meters, utility poles and overhead wires; parking lanes, double yellow centre line, lane ticks and two zebra crossings.
- **Vice Beach:** four extra umbrellas, towels and six sunbathers, a lifeguard tower at (222.6, 36) with a bored guard at the rail, a volleyball net and a sea wall. Shots from one camera at day 12:30, sunset 17:21 and night 21:30 (`beach_day`, `beach_sunset`, `beach_night`).
- **People and traffic at the reference angle:** 36 fixed actors. Golden-hour preset `ref_a`: 12 strip actors, 21-26 city pedestrians and 5 cars in view. Night preset `ref_b`: 21 strip actors, 1-10 city pedestrians and 6 cars in view, including the parked police car with flashing brake lights and a red tail light pool.
- **Light and colour:** golden-hour sun ramp, cream horizon and deeper upper-sky blue, fewer stars; teal-orange film grade (a ShaderPass after output) with a "Colour grade (teal-orange film look)" On/Off row in the Graphics menu (saved on the PC, default on); at night two neon point lights (pink at OCEAN VIEW, teal at DIXON, half strength), warm lobby glow and additive wet-road neon streaks.
- **Five gaps fixed this round:** street scale and density, golden-hour light, colour grade with toggle, crowd and traffic counts at the reference angle, and materials on the nearest surfaces (pavers, asphalt, kerbs, stucco walls, mullioned glass, warm lobby).
- **Measured against the reference:** side-by-side images against two official Rockstar GTA VI screenshots (Vice_City_24 = ref_a, Vice_City_06 = ref_b; the two images attached to the request did not arrive), numbered proofs, and the five biggest remaining gaps in plain words are in `shots/v23-EVIDENCE.md`. The build is still a low-poly game next to the reference: people, cars, paving and facade detail are the largest gaps.
- **Not proven:** Windows behaviour (the zip is built and hashed but not run on Windows), real GPU 60 fps, a physical controller, sound by ear.

Proof for every claim and the list of what is not proven: `shots/v23-EVIDENCE.md`. Update 18 (v2.7.0): release notes on GitHub and `shots/v22-EVIDENCE.md`; Update 17 (v2.6.0): release notes on GitHub and `shots/v21-EVIDENCE.md`; Update 16 (v2.5.0): `shots/v20-EVIDENCE.md`; earlier updates: `shots/v19-EVIDENCE.md`, `shots/v18-EVIDENCE.md`, ...
