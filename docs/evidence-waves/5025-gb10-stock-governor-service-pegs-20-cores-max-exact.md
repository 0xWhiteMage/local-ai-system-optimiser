# Wave: entry 5025 (2026-12-26)

## 5025. stock dgx spark runs nv-cpu-governor.service pinning all 20 cores at maximum frequency even when idle making the default configuration power-maximal — vendor behavior documented — https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805/8

- Grade: B+ (vendor configuration documented)
- Bucket: gb10. The stock behavior: nvidia ships the spark performance-pinned making idle power and thermals worse by default — vendor choice documented. explains cpu heat.
