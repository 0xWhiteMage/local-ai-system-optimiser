# Wave: entry 1832 (2026-12-25)

## 1832. hugepage fragmentation measured in production server workloads: fragmentation ratio 1.03x with 4k pages versus 2.15x with huge pages and worsening over time — long-lived objects pin pages — allocation trace replay — https://doi.org/10.1145/3373376.3378525
- Grade: A (peer-reviewed production trace analysis)
- Bucket: memory-management. The mechanism behind thp-always memory amplification: a handful of long-lived objects per hugepage prevents reuse — 1% of allocations living over 100s is enough. Fragmentation grows with uptime and workload variance. This is the precise mechanism connecting the redis/rss bloat measurements to allocation behavior: the bloat is not random, it is structurally worsening with server age. Another reason hugepages belong in engine-directed madvise for large homogeneous allocations, not system-wide.
