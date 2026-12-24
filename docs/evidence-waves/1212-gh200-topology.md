# Wave: entry 1212 (2026-12-24)

## 1212. gh200 memory paths measured: hbm triad 3.7 tb/s locked-clock-insensitive; cross-module staging only 133 gb/s; optimal cpu threads 32-36 not 72 — david ng benchmarking — https://dnhkng.github.io/posts/gh200-benchmarking/
- Grade: B+ (controlled dual-GH200 topology measurements)
- Bucket: memory-topology. Dual-GH200 topology measured: HBM Triad sustains 3.7 TB/s (93% peak) insensitive to power caps and clock locking — memory-system-bound not compute-bound — while cross-module traffic stages at only 133 GB/s. CPU inference optimal thread count is 32-36 of 72 cores: memory bandwidth saturates long before core count, and excess threads add contention without bandwidth.
