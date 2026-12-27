# Round 79 numbers (v3.58.0) — play-camera draw calls and triangles, caps

Before = v3.57.0, after = v3.58.0. Script `build/research/sc_r78_perf.cjs` (`R78_SHOTS=0 R78_SAMPLES=1`), Electron 45.8.2 + SwiftShader, 1280x720, 1 sample, day 13:00, night 21:36. beach_foot + washington (day/night) = v3.57.0, recorded by R78 with the same script/spots/settings (build/logs/r78_after_high.out, r78_after_low.out); street (day/night) = build/logs/r79_before_high.out, r79_before_low.out (v3.57.0 tree, run now). after_* = build/logs/r79_after_{high,low}.out (v3.58.0 tree).

| Tier | View | Time | Calls before -> after | d calls | % | Tris before -> after | d tris | % |
|---|---|---|---|---|---|---|---|---|
| High | beach foot | day | 703 -> 705 | +2 | +0.3% | 1,275,458 -> 1,276,022 | +564 | +0.0% |
| High | beach foot | night | 717 -> 736 | +19 | +2.6% | 1,278,334 -> 1,277,143 | -1191 | -0.1% |
| High | Ocean Drive street | day | 603 -> 568 | -35 | -5.8% | 1,521,633 -> 1,537,239 | +15606 | +1.0% |
| High | Ocean Drive street | night | 574 -> 591 | +17 | +3.0% | 1,527,265 -> 1,462,916 | -64349 | -4.2% |
| High | Washington Ave (inland junction) | day | 615 -> 708 | +93 | +15.1% | 934,016 -> 1,270,664 | +336648 | +36.0% |
| High | Washington Ave (inland junction) | night | 630 -> 710 | +80 | +12.7% | 922,784 -> 1,095,470 | +172686 | +18.7% |
| Low | beach foot | day | 386 -> 388 | +2 | +0.5% | 602,945 -> 603,509 | +564 | +0.1% |
| Low | beach foot | night | 402 -> 397 | -5 | -1.2% | 625,346 -> 618,331 | -7015 | -1.1% |
| Low | Ocean Drive street | day | 289 -> 291 | +2 | +0.7% | 686,563 -> 686,727 | +164 | +0.0% |
| Low | Ocean Drive street | night | 302 -> 306 | +4 | +1.3% | 686,231 -> 688,068 | +1837 | +0.3% |
| Low | Washington Ave (inland junction) | day | 497 -> 467 | -30 | -6.0% | 746,081 -> 625,955 | -120126 | -16.1% |
| Low | Washington Ave (inland junction) | night | 499 -> 483 | -16 | -3.2% | 655,057 -> 639,941 | -15116 | -2.3% |

## Caps (CAPS79, fixed at build, pooled, recycled)

| Cap | Value | What it covers |
|---|---|---|
| `skidMarks` | 240 | skid mark quads (drift, handbrake, burnout, wheelspin; surface colour) |
| `debris` | 48 | debris pieces (broken props + crash glass) |
| `bulletHoles` | 24 | bullet holes on cars |
| `breakables` | 22 | breakable objects: 6 bins, 5 hydrants, 5 signs, 3 fences, 3 awnings |
| `hardProps` | 26 | hard-prop mesh instances: 6 bins x1 + 5 hydrants x2 + 5 signs x2 |
| `softProps` | 21 | soft-prop mesh instances: 3 fences x3 + 3 awnings x4 |
| `gears` | 6 | forward gears (torque curve, auto up/down) |
| `suspensionCorners` | 4 | damped spring corners per car |
| `crushPanels` | 4 | crumple zones (front L, front R, bonnet, boot) |
| `mirrors` | 3 | mirrors (cabin + door) |
| `dashDisplays` | 1 | dashboard gear + speed display |
| `crackOverlays` | 1 | windscreen crack / shatter overlay |
| `wheelBendMax` | 1 | bent wheels per car |
| `driveByArm` | 1 | drive-by arm + gun |
| `bikeRider` | 1 | bike rider (leans with the bike) |
