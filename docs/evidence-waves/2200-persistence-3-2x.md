# Wave: entry 2200 (2026-12-25)

## 2200. persistence mode quantified operationally: model restore 21.63 versus 6.84 seconds — every nvidia-smi query reinitializes an idle gpu for about 2 seconds without it — controlled measurement — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf
- Grade: A- (controlled measurement)
- Bucket: gpu-power. The persistence value measured in a second operational dimension: not just startup — every monitoring interaction with an idle gpu pays the initialization tax without persistence. Telemetry itself becomes expensive. The already-recommended persistence target gains cross-system quantified support: 3.2x restore speedup plus eliminating per-query reinitialization.
