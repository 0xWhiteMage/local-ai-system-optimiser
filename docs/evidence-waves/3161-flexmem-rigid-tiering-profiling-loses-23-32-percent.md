# Wave: entry 3161 (2026-12-26)

## 3161. rigid tiered-memory management loses 23-32 percent versus adaptive profiling: invariant demotion rules and fixed warm ranges misplace pages as access patterns shift — measurement — https://www.usenix.org/system/files/atc24-xu-dong.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiering-management overhead quantified: static migration policies degrade as workloads phase-change — memory placement is a continuous control problem, not a configuration. Another replication of no-static-configuration at the memory-tier layer: the optimum moves, so feedback beats fixed policy. Consistent with senpai closed-loop evidence.
