# Wave: entry 4319 (2026-12-26)

## 4319. roughly 40 percent of zswap swap-in critical-path cpu cycles are bookkeeping not decompression in a production cloud deployment running nearly two years: disk-oriented indexing is the hidden compression tax — measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053

- Grade: A (production fleet measurement, SIGOPS)
- Bucket: linux-memory. The zswap bookkeeping tax replicated at production scale: disk-oriented swap indexing wastes 40 percent of compression cpu making compressed memory management-overhead-dominated — bookkeeping dominates. Decompression is minor. Design is disk-legacy.
