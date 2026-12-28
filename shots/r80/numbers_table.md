# Round 80 numbers (v3.59.0) — play-camera draw calls and triangles, caps

Before = v3.58.0, after = v3.59.0. Script `build/research/sc_r80_perf.cjs` (= `sc_r78_perf.cjs`, washington measured during the delivery job), Electron 45.8.2 + SwiftShader, 1280x720, 1 sample, day 13:00, night 21:36. Before logs `r79_after_{{high,low}}.out`, after logs `r80_after_{{high,low}}.out`.

| Tier | View | Time | Calls before -> after | d calls | % | Tris before -> after | d tris | % |
|---|---|---|---|---|---|---|---|---|
| High | beach foot | day | 705 -> 705 | +0 | +0.0% | 1,276,022 -> 1,276,022 | +0 | +0.0% |
| High | beach foot | night | 736 -> 719 | -17 | -2.3% | 1,277,143 -> 1,278,898 | +1755 | +0.1% |
| High | Washington Ave (inland junction, during a job) | day | 708 -> 630 | -78 | -11.0% | 1,270,664 -> 954,770 | -315894 | -24.9% |
| High | Washington Ave (inland junction, during a job) | night | 710 -> 634 | -76 | -10.7% | 1,095,470 -> 904,044 | -191426 | -17.5% |
| Low | beach foot | day | 388 -> 388 | +0 | +0.0% | 603,509 -> 623,980 | +20471 | +3.4% |
| Low | beach foot | night | 397 -> 402 | +5 | +1.3% | 618,331 -> 603,015 | -15316 | -2.5% |
| Low | Washington Ave (inland junction, during a job) | day | 467 -> 497 | +30 | +6.4% | 625,955 -> 669,269 | +43314 | +6.9% |
| Low | Washington Ave (inland junction, during a job) | night | 483 -> 514 | +31 | +6.4% | 639,941 -> 666,912 | +26971 | +4.2% |

## Caps (CAPS80, fixed at build, pooled, recycled)

| Cap | Value | What it covers |
|---|---|---|
| `jobs` | 8 | jobs in the list (JOBS80) |
| `contacts` | 4 | contacts, each with a drawn face, a colour and a voice line |
| `marker` | 1 | objective marker (1 ring + beam; moved, never cloned) |
| `rings` | 6 | checkpoint rings in one pool (6 torus rings; hidden when unused) |
| `routeDots` | 40 | route dots in 1 InstancedMesh (40 instances max; unused instances scaled to 0) |
| `cards` | 2 | fail / pass cards (1 fail card + 1 pass card, reused by every job) |
| `map` | 1 | pause map canvas (1) |
| `jobCars` | 4 | job cars taken from the world fleet (4 max, given back on finish) |
| `rivalCars` | 2 | rival cars in a race / chase (2) |
| `guard` | 1 | big-job guard (1) |
| `bag` | 1 | pick-up bag (1) |
