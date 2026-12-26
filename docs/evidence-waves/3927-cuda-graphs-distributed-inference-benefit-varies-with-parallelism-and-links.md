# Wave: entry 3927 (2026-12-26)

## 3927. cuda graph benefits on distributed inference vary with model size parallelism strategy and interconnect: static workloads benefit differently than dynamic — systematic evaluation — https://doi.org/10.1109/lanman69841.2026.11623563

- Grade: B+ (controlled measurement)
- Bucket: serving. The cuda-graph variability documented: launch-overhead elimination benefits are deployment-configuration-dependent — tensor parallelism and network links change whether launch or communication dominates. Decode optimization techniques interact with distributed topology. Engine features are configuration-sensitive.
