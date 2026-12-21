# Vice Harbor - Windows Desktop App

Update 17 (v2.6.0), "A City That Thinks" (the world reacts to what Amrit does), is the current build.

- **Download page:** https://vice-harbor-75dm0r.freebuff.site/download/
- **Direct zip (219,393,148 bytes / 209.2 MiB):** https://vice-harbor-75dm0r.freebuff.site/ViceHarbor-Windows-x64.zip
- **SHA-256 of the zip:** `4a40654dea4ad3da056c684689cd8e79dca60a78ff2316a867d6923ced6d0c3f`
- **Release notes:** https://github.com/Umbrit/vice-harbor/releases/tag/v2.6.0
- **Evidence file (numbered proofs + pictures):** shots/v21-EVIDENCE.md

## How to run

1. Unzip `ViceHarbor-Windows-x64.zip`.
2. Double-click `ViceHarbor.exe`.
3. Click **Click to play** on the title screen. Press **F11** to toggle fullscreen.
4. Optional flags: `ViceHarbor.exe --report`, `--debug`, `--benchmark` (same as earlier builds).

No installer is needed. Saves and audio settings are stored on your PC. If Windows SmartScreen shows a warning, click **More info**, then **Run anyway**.

## New in Update 17 (v2.6.0) - "A City That Thinks"

- **Traffic reacts:** a siren pulls cars to the kerb (10 of 10 in the test, 2.67 m sideways, mean 15.5 s stopped, "path cleared" log). A stalled car builds a queue (3 cars, 2 waited a mean 8.08 s, longest 12.33 s) and later cars steer around it (5.6 m gap, 40 m clear ahead). A low-speed crash (24 km/h) brings the other driver out: 3.28 m walk to your window, three lines of argument, back in the car, drives off at 46 km/h (filmstrip `r16_ev_argue_1..8`).
- **Pedestrians remember:** at 3 stars, 43 people in view, 19 recognised in 30 s (0.44 per 30 s; point 10, shout 10, phone 9). A drawn gun: 39 saw, 11 ran, 16 filmed. A body on the pavement: 33 saw, 15 ran, 11 gathered, 7 filmed. A car on the pavement: 31 saw, 7 ran, 10 gathered, 14 filmed. Day 11:00: 43 people on the street; night 23:00: 19 on the street (25 gone home), 10 winter coats, 4 pairs, 20 of 40 cars parked for the night.
- **Police escalate:** on foot: chase, radio call ("Suspect on foot at (8, 20). Request backup."), shout "Freeze! VHPD!", cuff reach at 2.3 m, cuffs on after 0.8 s. 4 stars: cordon at (0, 100) - two cruisers, 8 cones, 4 officers. 5 stars at night: Air One radio call, searchlight cone and pool on the suspect. Out of the 48 m search circle the escape timer counts 5.0 s down to 0 at 72 m and the stars clear ("WANTED CLEARED").
- **Stealth:** detection meter at 8 m fills 0 to 1 in 1.07 s when seen; stays at 0 for 3 s crouched in a park shadow or behind cover (line of sight blocked). Silenced pistol noise radius 5 m: a witness in earshot phones it in, stars 0 to 1 after 2.2 s; nobody in earshot: no call, no pursuit.
- **Time of day:** 08:00 rush (44 on the street, 28 of 40 cars moving, 4 shops open), 12:30 (44, 19 moving, 11 shops, 3 events), 18:30 (44, 12 moving, 8 shops, 1 event), 01:30 (20 on the street, 11 coats, 6 pairs, 30 of 40 cars parked, 5 shops including Club Neon, 2 events). Screenshots `r16_ev_tod_*.png`.
- **New street finds:** back-alley dice game at (-47, -46.5), 19:00-03:00: $40 stake, 45 % chance of the $100 pot (net +$60 win, -$40 loss). Salvage crate at (178.5, 58), 07:00-17:00: carry to Bay Pawn & Loan for $150; a dock worker who sees you take it calls it in (1 star). Lost wallet at (211, 14), 10:00-18:00: +$85; clean when the owner is not looking, 1 star when he sees you.

Proof for every claim and the list of what is not proven: `shots/v21-EVIDENCE.md`. Update 16 (v2.5.0): release notes on GitHub and `shots/v20-EVIDENCE.md`; earlier updates: `shots/v19-EVIDENCE.md`, `shots/v18-EVIDENCE.md`, ...
