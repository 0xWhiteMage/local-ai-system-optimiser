# Wave: entry 1115 (2026-12-24)

## 1115. memory.high throttles, memory.max kills: measured behaviour on a host without swap — devops-daily — https://devops-daily.com/posts/cgroup-v2-memory-high-vs-memory-max-measured
- Grade: B+ (controlled transient-scope measurements, systemd-documented methodology)
- Bucket: cgroup-memory. Controlled measurement: memory.max kills within 0.28-0.39s of breach while memory.high never kills but throttles allocations — the workload held 11-12 MiB over high after 150s. The canonical reference for why memory.high produces stalls rather than deaths.
