# Wave: entry 2418 (2026-12-25)

## 2418. zswap swap in critical path is 40 percent bookkeeping not decompression: disk oriented indexing retained though pages never reach disk — production measurement, redis p99 reduced 18.5 percent by fix — peer-reviewed — https://dl.acm.org/doi/full/10.1145/3828523.3857053
- Grade: A (peer-reviewed, production deployment)
- Bucket: memory-management. The zswap overhead anatomy quantified at production scale: the cost is legacy data structures, not compression — the implementation taxes what the concept doesn't. Swap-in latency 6.6-19.9us against 2.5-4.3 fixed. Memory compression's real cost is implementation-dependent, complicating universal zswap guidance — corroborates the project's read-only zram/zswap posture with mechanism evidence.
