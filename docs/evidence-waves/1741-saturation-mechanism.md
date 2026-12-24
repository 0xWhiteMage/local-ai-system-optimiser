# Wave: entry 1741 (2026-12-24)

## 1741. throughput saturation originates in attention kernels: constant arithmetic intensity as context grows drives dram saturation while compute stays far below limit — 55gb of memory allocation avoidable with saturation-aware batching — slim — https://arxiv.org/html/2607.29575
- Grade: A (hardware-profiling-rooted analysis)
- Bucket: serving-capacity. The batching-saturation mechanism finally attributed precisely: it is attention's context-length-dependent memory traffic, not raw batch size, that saturates DRAM. Means batching configuration is context-distribution-dependent — the same server saturates differently for different workloads. And most deployments over-allocate KV memory by tens of GB against achievable throughput: memory headroom can be reclaimed with zero throughput cost when you know the saturation point.
