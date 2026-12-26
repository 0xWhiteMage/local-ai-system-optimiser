# Wave: entry 3339 (2026-12-26)

## 3339. llm short-running kernels cause frequent power excursions that coarse power management cannot regulate: intra-gpu variability from edp peaks — fixing it gains 3-12 percent — measurement — https://arxiv.org/abs/2611.17206

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-power. The power-management timescale mismatch documented: ml kernels are shorter than the power control loop period — the hardware throttles after the kernel already finished. Decode iteration timescales defeat dynamic power management structurally. Explains run-to-run variance within a single gpu: power state depends on what ran microseconds ago, not just current work.
