# Wave: entry 1256 (2026-12-24)

## 1256. idle-but-allocated gpus run at maximum frequency: a100 holds max clock indefinitely after triton loads costing 20w; cuda context alone triggers it — cloud gpu power study — https://foci.uw.edu/papers/cal23-gpupower.pdf
- Grade: A- (controlled measurement on production-serving software)
- Bucket: idle-power. The idle-power mechanism identified: opening a CUDA context makes DVFS hold maximum frequency regardless of actual use — A100 continuously, RTX 6000 for ~20s after last use — costing 20-50W per GPU. Hardware DVFS can scale within nanoseconds so retention serves no purpose. Idle-but-allocated is the expensive state; truly-idle is cheap.
