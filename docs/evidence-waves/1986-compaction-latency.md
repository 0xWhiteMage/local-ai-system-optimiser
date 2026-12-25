# Wave: entry 1986 (2026-12-25)

## 1986. on-demand compaction hugepage allocation latency measured: median 1189 microseconds, p95 1484, worst 5701 on fragmented memory — manual compaction restores availability within one second — kernel measurement — https://nitingupta.dev/post/linux-kernel-hugepage-allocation-latencies/
- Grade: A- (controlled kernel measurement)
- Bucket: memory-fragmentation. The latency cost of fragmentation-driven compaction quantified per allocation: millisecond-scale stalls on every hugepage allocation once memory fragments. Manual compaction recovers a fragmented 32gb system in about one second — cheap to trigger, expensive to skip. The inference connection: engines allocating hugepages for weights/kv under fragmented conditions pay these stalls at load and growth time.
