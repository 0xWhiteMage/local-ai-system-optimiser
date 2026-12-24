# Wave: entry 1380 (2026-12-24)

## 1380. compression algorithm tradeoffs quantified: lz4 decompresses 4500mb per second while zstd gains 25 percent ratio at half the speed — comparative analysis — https://repository.kpi.kharkov.ua/handle/KhPI-Press/101777
- Grade: B+ (systematic cross-platform comparative study, >100h testing)
- Bucket: compression. The compression-algorithm frontier measured across platforms: LZ4 maximizes speed (decompression to 4,500 MB/s, 5-18% throughput edge in OLTP) while zstd level 3 maximizes effective capacity (12.8GB effective from 8GB physical, CR 2.38) at latency and CPU cost. On ARM the LZ4 advantage grows because CPU is scarce. Algorithm choice is workload-shaped: latency-critical paths want LZ4, capacity-critical want zstd — a genuine tradeoff, not a ranking.
