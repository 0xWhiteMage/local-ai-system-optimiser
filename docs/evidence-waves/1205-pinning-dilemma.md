# Wave: entry 1205 (2026-12-24)

## 1205. kv host-memory swapping ineffective unless pinned — but pinning removes os memory management — ipdps concurrency characterization — https://doi.org/10.1109/ipdps64566.2025.00108
- Grade: A (peer-reviewed, concurrency-controlled measurement)
- Bucket: kv-memory. The KV-cache memory-management dilemma measured: swapping strategies underperform unless host memory is pinned, but pinned memory removes the OS's ability to optimize — a fundamental tension. Large cache chunks additionally risk under-utilization. Host-memory KV offloading forces a choice between transfer efficiency and memory-management flexibility.
