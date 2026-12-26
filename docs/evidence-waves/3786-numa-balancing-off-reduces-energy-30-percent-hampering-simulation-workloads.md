# Wave: entry 3786 (2026-12-26)

## 3786. turning off automatic numa balancing reduces energy consumption about 30 percent for memory-intensive simulation workloads: the corrective mechanism itself wastes substantial energy — measurement — https://arxiv.org/abs/2607.22275

- Grade: B+ (controlled measurement)
- Bucket: numa. Additional evidence on numa balancing cost: page scanning and migration consume enough energy that disabling the machinery saves 30 percent for workloads that do not benefit — the energy cost goes unnoticed because correctness is unaffected. Autonuma is a workload-dependent tax not a universal good. Read-only numa posture validated.
