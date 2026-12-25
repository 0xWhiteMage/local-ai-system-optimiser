# Wave: entry 2285 (2026-12-25)

## 2285. intra-gpu power variability is significant for llm workloads: short kernels interact poorly with coarse power management — power excursions degrade performance 3-12 percent — measurement — https://arxiv.org/pdf/2611.17206
- Grade: A- (systematic measurement)
- Bucket: power. The power-management granularity mismatch mechanized: llm kernels are too short for the gpu's power-control loop to track — power excursions and throttling noise result. Explains part of the run-to-run variance in inference even on single hardware: power management itself injects noise at kernel timescales. Firmware-level mitigation improves performance — beyond os reach but diagnostic of variance sources.
