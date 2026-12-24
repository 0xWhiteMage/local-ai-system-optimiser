# Wave: entry 1346 (2026-12-24)

## 1346. proactive compaction proven effective for hugepage allocation: fragmented systems recover 750gb of hugepages with low latency impact at default tuning — merged feature measurements — https://lwn.net/Articles/817905/
- Grade: B+ (feature-author measurements, 1TB system)
- Bucket: compaction. The other side of compaction evidence: proactive compaction at default tuning demonstrably recovers hugepage availability on fragmented systems (750GB worth allocated in test) with bounded latency cost — the feature exists because fragmentation otherwise makes hugepages unavailable within hours. Compaction is a real tradeoff: the stalls are the price of the hugepage supply, which is why the answer is measurement-guided policy not blanket disable.
