# Wave: entry 2479 (2026-12-25)

## 2479. gpu decode energy measurement methodology: nvml power sampling cross validated against hardware energy counters agree within 2 percent only above 200ms — measurement methodology — https://arxiv.org/abs/2605.11999
- Grade: A- (measurement methodology)
- Bucket: measurement-methodology. Gpu energy measurement has a time-resolution floor: short operations can't be measured accurately by either sampling or counters. Decode-step energy is below reliable measurement resolution — per-token energy numbers carry methodological error. Measurement-aware reading of energy claims: energy-per-token for fast decode is partly extrapolation.
