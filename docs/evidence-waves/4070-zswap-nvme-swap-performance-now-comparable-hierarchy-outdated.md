# Wave: entry 4070 (2026-12-26)

## 4070. nvme ssd swap now matches zswap compressed-memory swap in throughput and tail latency: the compression-first hierarchy is outdated and no single static split wins — measurement — https://2025.eurosys.org/posters/final/eurosys25posters-final108.pdf

- Grade: A- (eurosys measurement)
- Bucket: linux-memory. The swap hierarchy inversion documented: modern nvme closes the gap with compressed memory swapping making the compression-first assumption obsolete — swap backend selection is now a workload-dependent split not a fixed hierarchy. Storage progress invalidated swap wisdom. Static swap configuration is wrong by construction.
