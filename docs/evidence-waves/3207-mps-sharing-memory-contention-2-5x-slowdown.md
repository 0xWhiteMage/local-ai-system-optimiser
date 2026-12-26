# Wave: entry 3207 (2026-12-26)

## 3207. mps gpu sharing degrades co-located applications up to 2.5x through memory subsystem contention: dram engagement persists at 60-100 percent versus 20 percent time-sliced — measurement — https://arxiv.org/html/2604.22430

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-memory. The sharing-isolation tradeoff mechanism nailed: spatial sharing without hardware isolation converts compute parallelism into memory serialization — the shared memory system is the contended resource, not the compute. Mig isolation resolves contention but rigid partitioning wastes capacity. Gpu multi-tenancy is a memory-partitioning decision, not a compute-partitioning one.
