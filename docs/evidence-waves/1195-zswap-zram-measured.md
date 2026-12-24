# Wave: entry 1195 (2026-12-24)

## 1195. zswap versus zram measured under pressure: lz4 speed versus zstd half-the-ram; both beat ssd swap 3-4x on compressible data — big iron measurement — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure
- Grade: B+ (controlled same-workload comparison, compressible and incompressible data separated)
- Bucket: swap. Controlled compressed-swap comparison: zstd holds the same data in less than half the RAM of lz4 (306 vs 727 MB) but takes twice as long per pass; both zswap configurations finish passes in 6-16s where SSD swap needs 28s — and no-swap means OOM. Incompressible data collapses the compression benefit entirely. The compressor choice is a latency/capacity trade-off with measured numbers, and data compressibility determines whether any of it matters.
