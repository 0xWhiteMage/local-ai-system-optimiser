# Wave: entry 3845 (2026-12-26)

## 3845. moe cpu-offload decode saturates at only 8 threads on a 12-core cpu because the bottleneck is dram bandwidth not compute: adding cores beyond saturation lowers throughput while pinning utilization at 100 percent — measurement — https://doi.org/10.1109/icitce70363.2026.11741414

- Grade: B+ (controlled measurement)
- Bucket: serving. The offload mechanism nailed with ofat isolation: expert placement trades throughput for vram nearly linearly and quantizations collapse into a narrow decode band because bandwidth dominates — core count and arithmetic width are both red herrings. Cpu-offload serving is memory-bound end to end. Thread tuning beyond the bandwidth ceiling is harmful.
