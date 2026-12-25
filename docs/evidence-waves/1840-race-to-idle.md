# Wave: entry 1840 (2026-12-25)

## 1840. counterintuitive energy result: higher compute frequency can reduce total inference energy by shortening execution enough to cut static leakage more than the dynamic power increase — sram-frequency analysis — https://arxiv.org/abs/2512.22066
- Grade: A- (simulation-based energy modeling)
- Bucket: gpu-power. The energy optimum is not always downward: race-to-idle physics means static energy accrues per second regardless of frequency, so slower execution can cost more total energy even at lower power. Complements the sweet-spot measurements — the knee position depends on the static/dynamic split of the specific hardware. Clock-cap decisions are energy-model-dependent, not universally downward.
