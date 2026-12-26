# Wave: entry 4562 (2026-12-26)

## 4562. zswap spends roughly 40 percent of swap-in critical-path cpu cycles on bookkeeping rather than decompression because of disk-oriented swap indexing retained despite compressed pages staying in memory — production measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053

- Grade: A- (production measurement, 2-year deployment, SIGOPS)
- Bucket: linux-memory. The zswap bookkeeping tax quantified: nearly half the swap-in cost is index management not compression making compressed memory savings partly offset by legacy design — 40 percent bookkeeping. Legacy design tax. Production validated.
