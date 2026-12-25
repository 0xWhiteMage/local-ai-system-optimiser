# Wave: entry 2312 (2026-12-25)

## 2312. cgroups do not fully prevent noisy neighbors even with cpu isolation: performance interference detectable through shared resources — measurement — https://doi.org/10.1145/3676151.3719376
- Grade: A- (controlled measurement)
- Bucket: containers. The isolation boundary quantified: even correctly configured cpu-isolated cgroups leak interference through shared memory bandwidth, caches, and io. Isolation is always partial — the degree depends on which resources the neighbor stresses. Memory-intensive neighbors defeat cpu isolation, matching the 22x-tail-degradation evidence. Container deployment of inference needs neighbor awareness, not just correct cgroups.
