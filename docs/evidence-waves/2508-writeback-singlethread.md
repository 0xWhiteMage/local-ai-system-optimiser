# Wave: entry 2508 (2026-12-25)

## 2508. writeback flushing is single threaded per device: saturated flush threads cause foreground dirty page backlog — parallelism across devices determines write throughput — measurement — https://arxiv.org/abs/2609.12597
- Grade: A- (measurement)
- Bucket: io-storage. The writeback-parallelism mechanism: dirty pages drain through one kernel thread per device — io heavy workloads on single devices bottleneck on kernel writeback, not the device. Storage layout decisions (multi-device) are performance decisions at the kernel level, invisible in device specs.
