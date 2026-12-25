# Wave: entry 2011 (2026-12-25)

## 2011. thp always on redis measured: throughput down 14.5 percent, p99 latency up 492 percent, rss up 49.7 — madvise statistically identical to never — controlled cross-platform measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (controlled measurement, two platforms, significance tested)
- Bucket: memory-hugepages. The strongest single-variable thp measurement in the ledger: automatic promotion is the harm (madvise identical to never), the costs are tail latency (5-6x), memory amplification (1.5x), and throughput simultaneously. Direct support for the thp target's conservative default while confirming madvise is safe where applications opt in. The memory amplification matters doubly on capacity-constrained inference hosts.
