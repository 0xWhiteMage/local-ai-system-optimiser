# Wave: entry 3176 (2026-12-26)

## 3176. overlapping communication slows concurrent gemms 1.23-1.32x in inference and up to 1.9x in training: the collective steals sms and competes for l2 bandwidth — hardware-counter measurement — https://doi.org/10.1109/lca.2026.3744334

- Grade: A (peer-reviewed measurement)
- Bucket: tensor-parallel. The overlap-is-not-free mechanism quantified with hardware counters: communication-computation overlap trades latency for throughput degradation of both — smaller gemms lose more. Explains why tensor-parallel scaling efficiency is worse than bandwidth arithmetic: the interference tax is structural. Capping collective sm footprints recovers ttft — engine-level mitigation.
