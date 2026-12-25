# Wave: entry 2332 (2026-12-25)

## 2332. zswap doubles database throughput versus disk swap when data compresses 3x: plus 93 percent at matched memory — but cpu bookkeeping 42 percent — controlled measurement — https://github.com/Percona-Lab/zram-zswap-db-benchmark
- Grade: A- (controlled benchmark)
- Bucket: memory-management. The compression-tier value proposition quantified precisely: when the working set compresses, zswap converts memory pressure into cpu cost with large net wins. But the benefit is compressibility-dependent — inference weights measured incompressible in earlier entries, so this win does not transfer. The zram/zswap question is data-dependent, which is why the project keeps it read-only advisory: correct configuration requires knowing your workload's compressibility.
