# Wave: entry 3546 (2026-12-26)

## 3546. single-gpu execution is optimal for decode-dominant workloads while tensor parallelism boosts prefill-dominant throughput 36.6 percent: the correct parallelism degree is workload-phase-dependent — measurement — https://arxiv.org/abs/2512.01644

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The parallelism inversion quantified: communication and synchronization costs outweigh compute parallelism in decode while prefill compute density absorbs them — the same hardware configuration is optimal or pessimal depending on request shape. Validates the gb10 tp-decode finding from the datacenter side. Parallelism configuration cannot be static for mixed workloads.
