# Wave: entry 2818 (2026-12-26)

## 2818. each developer who changes the oom killer heuristics makes them work for their use case while ruining things for everybody else — victim selection heuristics have varied considerably over time — kernel documentation — https://lwn.net/Articles/761118/

- Grade: A- (kernel community documentation)
- Bucket: linux-memory. The kernel community's own verdict on universal memory policy: even the oom killer — a single heuristic with one job — cannot be made correct for everyone simultaneously. The cgroup-aware redesign exists because per-process scoring is wrong for multi-tenant systems. If the kernel cannot universalize victim selection, no external tool can universalize memory configuration — the policy must be workload-owned.
