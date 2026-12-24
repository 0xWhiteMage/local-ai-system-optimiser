# Wave: entry 1488 (2026-12-24)

## 1488. gpu utilization metrics are frequency-dependent: sm utilization must be corrected for the clock state during measurement to be interpretable — nvml gpm analysis — https://dl.acm.org/doi/10.1145/3784828.3785156
- Grade: A- (peer-reviewed measurement methodology)
- Bucket: measurement. Utilization isn't a raw number: SM utilization metrics mix three clock regimes (inactive ~345MHz, active-idle ~1980MHz, active-load varies on H100) — the same kernel work reads as different utilization depending on what the clocks did. Utilization comparisons across systems or power states are invalid without frequency correction. Another measurement-layer trap: the metric changes meaning with the power state.
