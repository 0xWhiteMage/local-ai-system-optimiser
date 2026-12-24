# Wave: entry 1446 (2026-12-24)

## 1446. epyc memory bandwidth is ccd-partitioned: per-die bandwidth barely exceeds single-core levels making thread placement a bandwidth allocation — architecture measurement — https://dl.acm.org/doi/pdf/10.1145/3731599.3767707
- Grade: A (peer-reviewed measurement)
- Bucket: bandwidth-reality. Chiplet memory architecture measured: EPYC bandwidth doesn't scale smoothly with cores — each CCD contributes its own small bandwidth increment, so thread-to-die placement determines bandwidth allocation and thread counts not divisible by CCD count strand bandwidth. Thread placement on chiplet architectures is bandwidth partitioning: affinity decisions are memory-performance decisions.
