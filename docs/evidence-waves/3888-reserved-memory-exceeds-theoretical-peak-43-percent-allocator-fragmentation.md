# Wave: entry 3888 (2026-12-26)

## 3888. reserved gpu memory exceeds the theoretical peak by 43.1 percent at 32k context because allocator fragmentation and dynamic execution partitioning inflate real requirements: provisioning must oversize — measurement — https://arxiv.org/abs/2601.06562

- Grade: B+ (controlled measurement)
- Bucket: serving. The provisioning gap quantified: theoretical memory calculations underestimate real requirements by nearly half because allocators cannot pack transient peaks — capacity planning on model arithmetic alone under-provisions. Memory capacity is a fragmentation-inflated quantity. Peak memory is empirical not computable.
