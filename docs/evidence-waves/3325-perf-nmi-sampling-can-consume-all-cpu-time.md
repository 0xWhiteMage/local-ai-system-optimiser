# Wave: entry 3325 (2026-12-26)

## 3325. perf nmi sampling can stack until nothing else executes: the kernel self-throttles at configurable percentages because unthrottled measurement consumes the machine — documentation — https://kernel.org/doc/html/v5.18/admin-guide/sysctl/kernel.html

- Grade: A (vendor documentation)
- Bucket: measurement. The observer-cost safeguard documented: perf sampling in nmi context can starve all normal execution — the kernel ships with throttle limits because measurement overhead is unbounded without them. Reinforces the perf-perturbation evidence with mechanism: profiling infrastructure does not respect the workload it measures.
