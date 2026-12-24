# Wave: entry 1252 (2026-12-24)

## 1252. numa migration kernel cost measured: disabling automatic migration yields 2.4x geomean speedup on interleaved allocations — intel technical measurement — https://www.intel.com/content/www/us/en/developer/articles/technical/measuring-impact-of-numa-migrations-on-performance.html
- Grade: B+ (vendor controlled measurement, kernel time attribution)
- Bucket: numa. The cost of automatic NUMA migration measured directly: kernel time spent migrating pages dominates execution for large interleaved workloads — disabling migration cuts kernel time to near-zero with geomean speedups of 2.4x (interleave) and 1.6x (blocked). Migration is not free background optimization; for long-running memory-pinned workloads it is pure overhead after initial placement.
