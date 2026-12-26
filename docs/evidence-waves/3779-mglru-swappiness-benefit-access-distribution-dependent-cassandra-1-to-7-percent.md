# Wave: entry 3779 (2026-12-26)

## 3779. mglru throughput benefit varies 1 to 7.5 percent by access distribution with swappiness at minimum versus off: memory management value is distribution-dependent even within one application — measurement — https://lore.kernel.org/all/20211202062806.80365-1-bot@edi.works/

- Grade: A- (upstream kernel benchmark)
- Bucket: linux-memory. Kernel-developer evidence that memory management outcomes depend on workload access patterns: exponential random and zipfian distributions yield different gains from identical configurations — swappiness value cannot be universal because the benefit depends on how the workload reuses memory. Validates read-only swappiness posture. Even upstream measures per-distribution.
