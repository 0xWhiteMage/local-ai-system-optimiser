# Wave: entry 1535 (2026-12-24)

## 1535. isa-dependent co-location collapse measured with counter evidence: avx+f16c throughput falls 49 percent by 3 instances while no-avx falls 1 percent — dram bandwidth at 76 percent of peak — contention decomposition — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (controlled measurement with uncore IMC counters)
- Bucket: contention. The contention-cliff mechanism instrumented in detail: vectorized instruction streams saturate DRAM bandwidth at 76% of peak by 3 co-located instances (throughput -49%) while scalar streams fall only 1% — yet tail latency jumps 4-6x at the same instance count for ALL ISAs. Throughput loss is ISA-dependent; tail-latency collapse is universal. Bank conflicts and row-buffer effects, not pipeline saturation, mediate the degradation — memory-system microarchitecture determines serving density.
