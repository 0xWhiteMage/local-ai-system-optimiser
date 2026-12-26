# Wave: entry 4476 (2026-12-26)

## 4476. zswap spends roughly 40 percent of swap-in critical-path cpu cycles on bookkeeping rather than decompression because it retains disk-oriented swap indexing red-black-tree lookup and slot allocation — production measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053

- Grade: A (production measurement, SIGOPS)
- Bucket: linux-memory. The zswap bookkeeping tax documented: compressed memory inherits disk swap machinery making half the cost metadata not compression — bookkeeping is 40 percent. Disk tax persists. Optimization possible.
