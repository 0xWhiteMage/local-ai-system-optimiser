# Wave: entry 3008 (2026-12-26)

## 3008. filesystem comparison on nvme: ext4 consumes up to 65 percent less power, xfs leads high-concurrency reads, btrfs lowest latency at low concurrency but energy overhead at high — measured comparison — https://doi.org/10.1007/978-3-032-23304-2_20

- Grade: A- (peer-reviewed measurement)
- Bucket: storage. Filesystem selection is a three-way workload-dependent split even on identical hardware: throughput, latency, and energy each crown a different winner depending on concurrency. No universal filesystem recommendation exists for inference hosts — the correct choice depends on whether the workload is model loading, checkpoint writing, or serving. Storage configuration is workload-shape-determined throughout the stack.
