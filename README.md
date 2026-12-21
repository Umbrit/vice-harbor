# Vice Harbor - Windows Desktop App

Update 16 (v2.5.0), "Feel" (how it feels to move and to fight), is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,365,482 bytes / 209.2 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `5a4a0915a0180f8d64d173e8704bb18efe897823532673bf193aa1145b4e2485`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.5.0
- **Evidence file (numbered proofs + before/after pictures):** shots/v20-EVIDENCE.md

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional flags: `ViceHarbor.exe --report`, `--debug`, `--benchmark` (same as earlier builds).

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 16 (v2.5.0) - "Feel"

- **Locomotion:** code-solved foot planting (foot slide per step: jog 69 cm -> 0.3 cm, walk 7.1 -> 0.4, sprint 2.3 -> 0.0, strafe/back-pedal 117-165 -> 0.0, crouch walk 23 -> 0.0), lean into turns and feet that pivot, new strafe / back-pedal / crouch-walk gait, kerbs and slopes, vault and mantle (low wall, fence, bin, window) with fixed durations, cover on walls and cars (slide, blind fire, pop out), ragdoll get-up from the landed pose.
- **Shooting and melee:** controllable recoil climb with recovery, hit flinch, persistent bullet decals, timed jab / shove / block (10-frame strips), officers that call out, flinch and dive for cover at 6 / 15 / 30 m.
- **Vehicles:** per-class handling with suspension travel, body roll and weight shift, tyre marks and chirp on grip break, gear shifts in the engine sound, dump valve on fast cars, and a 2-minute drive test (Harbor Bridge + Hills Road) printing top speed, 0-60, braking distance and max lateral g.
- **Camera:** over-the-shoulder aim (50 % at 0.067 s, 95 % at 0.283 s), shoulder swap on N, subtle aim assist (max 1.35 deg), quick-settling shake (100 ms).
- **First launch:** picks a graphics tier from the GPU (not from a slow-VM guess) and shows it in a banner; aims at 60 fps. High tier on the GPU-less build VM runs at 1.0 fps, so 60 fps on real hardware is not proven there.

Proof for every claim, before/after numbers, pictures and the list of what is not proven: `shots/v20-EVIDENCE.md`. Earlier updates (v2.4.0 and before): release notes on GitHub and `shots/v19-EVIDENCE.md`, `shots/v18-EVIDENCE.md`, ...
