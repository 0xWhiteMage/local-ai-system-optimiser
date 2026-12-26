# Wave: entry 2680 (2026-12-26)

## 2680. gb10 clock cap fifth replication with sweep: 2200 is the knee, decode minus 1 percent within noise, power minus 36 percent, prefill plus 3.9-13 percent — stock power-limited to 2455 not 3003 spec — agent-driven harness — https://github.com/agjs/gb10-clock-cap

- Grade: B+ (independent target-hardware reproduction, fifth)
- Bucket: gb10-clocks. The 2200 knee replicated a fifth independent time on target hardware, now with a full sweep: 2000 costs 2.7 percent decode for another 11W, 1800 costs 3.9 percent — the knee is real and measurable per-workload. Stock is power-limited to ~2455MHz not the 3003 spec, so a 2200 cap is a 9 percent reduction not 27. Decode-only benchmarks report the cap as free, which is wrong for long-context work — prefill takes the whole cost. The harness itself is agent-driven measurement infrastructure with preflight gates, interleaved A/B, drift checks — convergent evolution with this project's measurement posture.
