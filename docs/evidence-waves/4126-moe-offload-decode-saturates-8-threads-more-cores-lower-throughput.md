# Wave: entry 4126 (2026-12-26)

## 4126. moe cpu offload decode saturates at only 8 threads with additional cores actively lowering throughput while driving utilization to 100 percent: offload decode is dram-bandwidth-governed not core-count-governed — measurement — https://doi.org/10.1109/icitce70363.2026.11741414

- Grade: A- (controlled measurement)
- Bucket: serving. The offload thread inversion quantified: beyond bandwidth saturation adding cpu threads reduces throughput because contention costs exceed parallelism gains making thread count an inverse performance lever past saturation — more threads is slower when memory-bound. Cpu count is not throughput. Bandwidth caps thread scaling.
