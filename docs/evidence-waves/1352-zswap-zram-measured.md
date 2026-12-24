# Wave: entry 1352 (2026-12-24)

## 1352. zswap versus zram measured under memory pressure: zswap holds everything in compressed ram with zero disk io while zram spills massively to backing store — controlled comparison — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure
- Grade: A- (controlled interleaved measurement, compressible and incompressible data separated)
- Bucket: swap. The zswap/zram tradeoff measured cleanly: on compressible data zswap with zstd holds 1,885MB in only 320MB RAM with ZERO disk I/O, while zram spills 1.5M pages to its backing device — but on incompressible data zram wins because it passes through fast while zswap wastes compression effort (pass 1: 53.7s vs 5.1s). Neither dominates: the right choice depends on data compressibility — and inference KV-cache data is documented near-incompressible, corroborating the read-only advisory stance.
