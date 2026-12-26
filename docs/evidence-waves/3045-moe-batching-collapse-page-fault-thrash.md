# Wave: entry 3045 (2026-12-26)

## 3045. moe batch scaling collapses at batch 32: concurrent streams page-fault storms push the os memory manager into thrash with effective io falling to 0.35 gb/s — measurement — https://arxiv.org/html/2608.18261

- Grade: A- (pre-registered measurement study)
- Bucket: linux-memory. The concurrency-thrash cliff in offload serving: batching should amortize the weight sweep but the os fault machinery becomes the bottleneck first — more parallelism means fewer bytes delivered. Validates the mmap-cliff evidence pattern: memory-management overhead inverts the expected scaling exactly where the workload most needs it. Offload serving capacity is os-limited, not device-limited, at high concurrency.
