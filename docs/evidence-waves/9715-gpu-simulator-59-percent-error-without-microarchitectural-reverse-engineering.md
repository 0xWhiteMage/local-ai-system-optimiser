# Wave: entry 9715 (2026-12-26)

## 9715. Reverse-engineering measurement on NVIDIA L40: ray-tracing behavior includes undocumented asymmetric interference across paired SMs, shared cache replacement policies, and nonlinear live-state overheads invisible in APIs — a simulator incorporating them matches exact hardware test sequences for 3,883 of 4,096 rays versus 2,096 for the best prior simulator, achieving 6.72% dispatch-time error where the prior art shows 53-59%. GPU performance simulation without microarchitectural reverse-engineering is off by half: undocumented implementation detail dominates behavior, so simulation-based architectural conclusions require validation against measured hardware idiosyncrasy. https://arxiv.org/abs/2612.40742

- Grade: A-
- Bucket: measurement-validity
