# Wave: entry 2169 (2026-12-25)

## 2169. moe offload decode saturates at 8 threads on a 12-core part: adding cores lowers throughput while utilization hits 100 percent — quantizations collapse into a narrow decode band because bandwidth not compute is binding — 80-configuration campaign — https://doi.org/10.1109/icitce70363.2026.11741414
- Grade: A- (controlled ofat campaign)
- Bucket: cpu-inference. The offload thread-saturation point measured precisely: dram bandwidth saturates before cores do — beyond 8 threads the added parallelism only adds contention. And quantization stops mattering for speed under full offload: 2-bit through 8-bit within a 2x decode band because the bottleneck is bytes-moved-per-second not arithmetic. The transferable mechanistic result: moe-offload decode is governed by dram bandwidth, not core count or arithmetic width.
