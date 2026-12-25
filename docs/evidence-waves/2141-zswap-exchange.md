# Wave: entry 2141 (2026-12-25)

## 2141. zswap costs 10.29 percent execution time for 12.5 percent memory savings: compression is a capacity-performance tradeoff with measurable exchange rate — cloud measurement — https://doi.org/10.1145/3828523.3857053
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The zswap exchange rate measured: roughly 1 percent throughput per 1.2 percent capacity. Whether compression wins depends entirely on whether memory or cpu is the binding constraint — for memory-bandwidth-bound inference, spending cpu to save memory is often the wrong direction of trade. Quantifies what the zram-wasted-memory evidence implied: compression is never free.
