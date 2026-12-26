# Wave: entry 4508 (2026-12-26)

## 4508. without per-tenant cgroup memory quotas cache thrashing raises file-backed task completion from 8.5 to 48.1 seconds representing 5.7x slowdown making memory isolation mandatory — measurement — https://cis.temple.edu/~jiewu/research/publications/Publication_files/Architecture%20I%20-%20AEQUAMEM%ef%bc%9a%20Why%20Reclaim%20at%20Local%20Limits%20When%20You%20Can%20Borrow%20Idle%20Capacity%20from%20Other%20Tenants%ef%bc%9f.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The isolation necessity quantified: memory monopolization multiplies latency 5.7x making cgroup memory limits protective not optional — isolation prevents 5.7x slowdown. Monopolization costs. Limits mandatory.
