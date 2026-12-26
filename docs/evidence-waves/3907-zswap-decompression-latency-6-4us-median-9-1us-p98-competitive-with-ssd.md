# Wave: entry 3907 (2026-12-26)

## 3907. zswap decompression costs 6.4 microseconds median and 9.1 at p98 making it latency-competitive with the fastest ssds and remote memory: compression beats io at the margin — measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A (asplos warehouse-scale measurement)
- Bucket: linux-memory. The zswap latency quantified at warehouse scale: microseconds versus tens of microseconds for storage — compression-based reclaim is fast enough for warm memory not just cold. The cpu cost is the real bill not the latency. Zswap validates as least-bad overflow with measured numbers.
