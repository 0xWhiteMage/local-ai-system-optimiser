# Wave: entry 4649 (2026-12-26)

## 4649. userspace oom killing exhibits 2.7 second delays under memory pressure because sigkill delivery fails when cpu time is consumed by kernel reclaim and the monitor itself gets descheduled — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The userspace oom structural failure: the killer depends on the very resources the system has run out of making detection and delivery unreliable exactly when needed — kill delayed 2.7s. self-defeating. kernel reclaim eats cpu.
