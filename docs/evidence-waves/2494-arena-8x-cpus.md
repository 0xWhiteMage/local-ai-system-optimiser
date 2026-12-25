# Wave: entry 2494 (2026-12-25)

## 2494. glibc arena count scales 8x cpu count in containers: thread pools spawn arenas that each retain peak memory — container measurement — https://drillcheck.app/learn/malloc-arenas
- Grade: B+ (controlled container measurement)
- Bucket: memory-management. The arena-multiplication mechanism: containers seeing many cpus spawn proportional arenas — 40 worker threads means 40 independent memory-retention heaps. Container deployment amplifies the python memory ratchet. The cpu-count-visible-to-container affects memory behavior — another container-configuration trap connecting to the cgroup detection evidence.
