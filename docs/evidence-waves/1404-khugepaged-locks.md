# Wave: entry 1404 (2026-12-24)

## 1404. khugepaged scans hold page locks for up to 6 milliseconds: background collapse produces user-visible latency spikes — kernel-thread probing measurement — https://alexandrnikitin.github.io/blog/transparent-hugepages-measuring-the-performance-impact/
- Grade: B+ (production probing measurement, 24h kernel tracing)
- Bucket: thp. The khugepaged latency mechanism measured directly: the background collapse thread runs scan passes up to 6.4ms while holding locks on the pages it inspects — invisible in throughput but visible in tail latency. Meanwhile THP benefit at the same site was real (p95 improved ~1ms). The THP tradeoff in one measurement: median/tail improvements against compaction spikes — exactly why madvise-tiering is the correct answer.
