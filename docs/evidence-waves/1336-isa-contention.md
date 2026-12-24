# Wave: entry 1336 (2026-12-24)

## 1336. co-location degradation is isa-dependent: avx instances lose 49 percent throughput at density 3 while no-avx loses 1 — but the tail cliff is universal — contention study — https://doi.org/10.5753/eradse.2026.32781
- Grade: A (peer-reviewed, instrumented with IMC counters and scheduler stats)
- Bucket: contention. Multi-instance inference contention anatomy: throughput degradation is ISA-dependent (AVX+F16C -49% vs No-AVX -1% at density 3) but the TBT p99 cliff arrives at the same density for all ISAs (3.9-5.8x at N=4) — the tail transition is a memory-system property independent of compute width. Mean bandwidth at 76% of peak is where the tail collapses: corroborating the contention-is-stalls finding with instruction-level granularity.
