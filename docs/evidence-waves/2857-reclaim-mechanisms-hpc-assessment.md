# Wave: entry 2857 (2026-12-26)

## 2857. assessing page reclamation mechanisms: 2qlru versus mglru across hpc database and graph workloads on dual-numa server — benchmark suite evaluation — https://dl.acm.org/doi/10.1145/3731599.3767537

- Grade: B+ (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-mechanism comparison is workload-split: different mechanisms win different workload classes on identical hardware — the kernel cannot ship a universally best reclaim policy because the workloads differ structurally. Reclaim is the deepest layer of the no-universal-configuration evidence: even the mechanism choice, not just its parameters, is workload-dependent.
