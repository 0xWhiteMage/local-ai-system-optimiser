# Wave: entry 2695 (2026-12-26)

## 2695. schedutil pelt overestimates true cpu load by up to 27 percent on arm big.little due to memory stalls — unnecessary frequency boosts and energy waste — stall-aware correction cuts big-cluster power 35-55 percent at under 4.2 percent performance cost — measurement — https://doi.org/10.1109/eitce70137.2026.11634365

- Grade: A- (peer-reviewed measurement)
- Bucket: cpufreq. The mechanism of schedutil's energy waste identified: memory-stall time counts as utilization in PELT, so memory-bound workloads (exactly what decode is on the cpu side) drive frequency boosts that buy nothing. Correcting for stall ratio saves 35-55 percent of big-cluster power at negligible cost. Decode-shaped workloads are precisely the case where the stock governor is most wrong — direct mechanism support for cpugov's premise while again showing the fix is research-grade, not a shipping configuration.
