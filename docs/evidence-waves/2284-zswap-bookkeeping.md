# Wave: entry 2284 (2026-12-25)

## 2284. zswap bookkeeping consumes 40 percent of swap-in critical path: disk-oriented indexing legacy — pte-encoded metadata cuts swap-in latency 6.6-19.9 to 2.5-4.3 us — production measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053
- Grade: A (production deployment measurement)
- Bucket: memory-management. The zswap overhead mechanism nailed at production scale: most of the cost is software bookkeeping legacy, not compression math. The fix is kernel-level. Quantifies why compression tier performance varies — implementation artifacts dominate algorithmic costs. Memory compression's real cost structure is engineering-debt-shaped.
