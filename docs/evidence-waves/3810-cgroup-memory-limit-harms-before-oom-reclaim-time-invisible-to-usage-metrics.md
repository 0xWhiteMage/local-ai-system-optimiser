# Wave: entry 3810 (2026-12-26)

## 3810. cgroup memory limits degrade performance long before oom kills because reclaim consumes execution time invisible in memory usage metrics: raw usage shows proximity not damage — measurement — https://cis.temple.edu/~jiewu/research/publications/Publication_files/Architecture%20I%20-%20AEQUAMEM%EF%BC%9A%20Why%20Reclaim%20at%20Local%20Limits%20When%20You%20Can%20Borrow%20Idle%20Capacity%20from%20Other%20Tenants%EF%BC%9F.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The cgroup-limit hidden cost documented: memory limits are not free isolation because approaching them triggers continuous reclaim that steals cpu and blocks allocations — observability of the cost requires psi not usage counters. Memory isolation mechanisms tax the isolated. Limits protect neighbors at the expense of the limited.
