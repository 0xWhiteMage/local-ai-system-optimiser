# Wave: entry 3997 (2026-12-26)

## 3997. linux scheduler performance bugs leave cores idle while threads wait causing 13-24 percent degradation on typical workloads and worse on many-core machines: basic scheduler invariants break under complexity — measurement — https://www.usenix.org/system/files/login/articles/login_winter16_02_lozi.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The scheduler invariant violations documented: increased hardware complexity introduced bugs where runnable threads starve beside idle cores — correctness of core utilization cannot be assumed making utilization metrics partially unreliable. The scheduler violates its own contract. Kernel correctness is workload-dependent.
