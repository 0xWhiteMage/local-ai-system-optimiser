# Wave: entry 2321 (2026-12-25)

## 2321. cgroup oom fires with gigabytes free on the host: memory.max is the only constraint that matters — victim scoring denominator changes with cgroup size — kernel documentation — https://kernel-internals.org/mm/memcg-oom/
- Grade: A (kernel documentation)
- Bucket: containers. The container-memory model precisely documented: cgroup oom is independent of system memory — and oom_score_adj effect scales with cgroup size, not system ram. Inference containers die at their limit regardless of free host memory. Capacity configuration is absolute inside containers, validating the cgroup detection integration's framing.
