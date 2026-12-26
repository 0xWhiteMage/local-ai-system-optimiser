# Wave: entry 2931 (2026-12-26)

## 2931. dirty ratio is a percentage of dirtyable memory not installed ram: anonymous memory shrinks the base so two identical machines get different thresholds — measured 147mib ceiling at ratio 1 against 14.9gib dirtyable — kernel source plus measurement — https://maxdoubin.com/writeback

- Grade: B+ (controlled measurement with kernel source)
- Bucket: linux-memory. The dirty-writeback arithmetic corrected: the denominator excludes anonymous memory, so inference hosts with large model allocations have far lower writeback thresholds than the same hardware serving files — the sysctl means something different on every workload. Universal dirty-ratio advice is incoherent without knowing the anonymous-memory share. Another replication of no-universal-configuration at the kernel-arithmetic level.
