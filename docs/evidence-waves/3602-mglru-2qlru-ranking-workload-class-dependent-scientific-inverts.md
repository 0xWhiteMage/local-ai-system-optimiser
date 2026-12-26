# Wave: entry 3602 (2026-12-26)

## 3602. mglru outperforms 2qlru by 13-56 percent on database workloads but 2qlru outperforms by 15 percent on phase-changing scientific workloads: reclaim policy ranking is workload-class-dependent — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-policy inversion documented: scientific applications change active regions frequently as computational phases transition defeating frequency-based generation ordering — mglru wins stable hot-region workloads loses dynamic ones. Even the kernel-default choice is workload-dependent. No eviction policy is pareto-optimal.
