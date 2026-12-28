# Round 81 numbers (v3.60.0) — play-camera draw calls, triangles and frame ms, before (v3.59.0) and after (v3.60.0)

Script `build/research/sc_r81_perf.cjs` (= `sc_r80_perf.cjs` + rAF frame ms), Electron 45.8.2 + SwiftShader (software GL on the Linux build VM, so frame ms are seconds not 16 ms), 1280x720, 1 sample per view, day 13:00, night 21:36, clear weather. Washington Ave measured with the R80 delivery job live. Before = v3.59.0 web tree (`build/r80/fresh/.../web`), after = v3.60.0 (`public/`). Logs: `build/logs/r81_before_{high,low}.out`, `r81_after_{high,low}.out`.

| Tier | View | Time | Calls before -> after | d calls | % | Tris before -> after | d tris | % | Frame ms before -> after (SwiftShader) | % |
|---|---|---|---|---|---|---|---|---|---|---|
| High | beach foot | day | 705 -> 728 | +23 | +3.3% | 1,276,022 -> 1,303,159 | +27137 | +2.1% | 3683 -> 4950 | +34.4% |
| High | beach foot | night | 716 -> 745 | +29 | +4.1% | 1,256,839 -> 1,282,816 | +25977 | +2.1% | 4100 -> 3817 | -6.9% |
| High | Washington Ave (inland junction, during a job) | day | 621 -> 619 | -2 | -0.3% | 941,880 -> 926,075 | -15805 | -1.7% | 3850 -> 5616 | +45.9% |
| High | Washington Ave (inland junction, during a job) | night | 625 -> 625 | +0 | +0.0% | 876,044 -> 837,578 | -38466 | -4.4% | 3083 -> 3667 | +18.9% |
| Low | beach foot | day | 388 -> 411 | +23 | +5.9% | 623,980 -> 635,847 | +11867 | +1.9% | 1667 -> 1633 | -2.0% |
| Low | beach foot | night | 401 -> 426 | +25 | +6.2% | 603,011 -> 615,316 | +12305 | +2.0% | 2333 -> 1567 | -32.8% |
| Low | Washington Ave (inland junction, during a job) | day | 505 -> 507 | +2 | +0.4% | 750,434 -> 752,769 | +2335 | +0.3% | 2283 -> 1650 | -27.7% |
| Low | Washington Ave (inland junction, during a job) | night | 508 -> 503 | -5 | -1.0% | 646,332 -> 630,700 | -15632 | -2.4% | 1617 -> 1600 | -1.1% |

Caps added in R81 (`CAPS81` in `public/life81.js`): 1 posed driver mesh + (42% of cars) 1 passenger mesh per car with a cabin (the two busts share one material and 12+12 geometry variants; no new pools); 8 talk groups (5 pairs + 3 threes = 19 people, all from the existing character assets); 6 shop customers; 28 umbrella instances in 1 InstancedMesh (1 draw call); 24 wiper blades in 1 InstancedMesh (1 draw call); 3 tyre-spray particles per frame from the existing fx pool.
