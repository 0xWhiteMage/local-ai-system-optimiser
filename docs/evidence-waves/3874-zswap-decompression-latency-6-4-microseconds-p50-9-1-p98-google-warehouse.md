# Wave: entry 3874 (2026-12-26)

## 3874. zswap decompression costs 6.4 microseconds at p50 and 9.1 at p98 measured in warehouse-scale production: compressed memory is fast enough for many reclaim purposes — measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A+ (production warehouse measurement)
- Bucket: linux-memory. The zswap latency floor quantified at google scale: decompression is microsecond-scale making compressed memory a viable middle tier — far below disk swap latency. Memory compression tradeoffs are quantifiable. The compression tier fills the latency gap between dram and storage.
