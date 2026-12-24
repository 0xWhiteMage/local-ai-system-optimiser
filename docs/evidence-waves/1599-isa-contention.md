# Wave: entry 1599 (2026-12-24)

## 1599. co-located cpu inference degradation is isa-dependent: avx instances lose 49 percent throughput by 3 co-runners while scalar loses 1 percent — bank conflicts not bandwidth are the mechanism — contention measurement — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (systematic measurement)
- Bucket: contention. Interference between co-located inference instances depends on instruction set: AVX+F16C throughput halves by the third co-runner while scalar builds are nearly insensitive — because vectorised memory access patterns generate DRAM bank conflicts, not raw bandwidth saturation (mean bandwidth at only 76% of peak when degradation hit). TBT p99 jumps discontinuously 4-6x at a critical instance count regardless of ISA. Co-location density limits are microarchitecture-specific: capacity planning from one build does not transfer.
