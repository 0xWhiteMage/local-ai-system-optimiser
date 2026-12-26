# Wave: entry 3150 (2026-12-26)

## 3150. nvidia built-in power sensors sample only 25 percent of runtime on a100 and h100: energy measurements can drastically under or overestimate — 70-gpu study — https://doi.org/10.1109/sc41406.2024.00028

- Grade: A (peer-reviewed measurement)
- Bucket: measurement-methodology. The energy-measurement trap quantified: the standard tool undersamples high-frequency power variation — energy-per-token comparisons built on nvidia-smi carry systematic error invisible in the numbers. Validates measurement-methodology caution throughout the ledger: power evidence requires validated sampling, and dcgm at 100ms outperforms nvidia-smi at any interval.
