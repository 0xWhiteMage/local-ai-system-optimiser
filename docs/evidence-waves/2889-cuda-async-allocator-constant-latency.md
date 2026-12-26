# Wave: entry 2889 (2026-12-26)

## 2889. host-initiated cuda memory allocators characterized: legacy allocator size-dependent latency versus asynchronous near-constant microsecond scale — concurrency scaling limits — quantitative characterization — https://doi.org/10.1109/ipdpsw71298.2026.00026

- Grade: B+ (peer-reviewed measurement)
- Bucket: gpu-memory. The allocator-choice performance difference quantified: allocation latency is a configuration decision with order-of-magnitude consequences — legacy allocators scale cost with size while async allocators do not. Memory management inside the gpu stack has the same shape as host memory management: mechanism choice matters more than parameter tuning, and the right mechanism depends on allocation patterns.
