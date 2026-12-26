# Wave: entry 4678 (2026-12-26)

## 4678. single-core memory bandwidth is capped by little law at outstanding-misses divided by latency giving 23.6 gb/s theoretical and 19-22 gb/s measured on xeon max making per-core bandwidth architecturally fixed — measurement — https://www.ixpug.org/images/docs/ISC23/McCalpin_SPR_BW_limits_2023-05-24_final.pdf

- Grade: A- (controlled measurement, vendor-grade)
- Bucket: linux-memory. The single-core bandwidth ceiling exact: concurrency times cacheline over latency bounds per-core bandwidth making single-threaded memory work architecturally limited regardless of socket bandwidth — 20 gb/s per core. littles law. fixed ceiling.
