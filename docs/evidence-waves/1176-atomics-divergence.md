# Wave: entry 1176 (2026-12-24)

## 1176. gpu atomics vendor divergence: nvidia 2.4-3.5ns stable versus amd self-contention 85-100ns at scale — ACM measurement — https://doi.org/10.1145/3764860.3768338
- Grade: A (peer-reviewed, four GPUs across two architectures each, 1024-measurement baseline)
- Bucket: hardware-divergence. Uncontended atomics: NVIDIA stable at 2.4-3.5ns regardless of repetition count; AMD starts at 6.5-7ns but degrades to 85-100ns at 1024 repetitions — self-contention within the GPU. Atomic-heavy kernel performance is vendor-architecture divergent by an order of magnitude, explaining cross-platform kernel-performance portability failures.
