# Wave: entry 3364 (2026-12-26)

## 3364. the os memory subsystem accounts for up to one third of total execution time on 128 cores with page zeroing consuming 40 percent of fault time: memory management is the workload — measurement — http://dl.acm.org/doi/10.1145/2492408.2492414

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-management overhead scale documented: at high core counts kernel memory operations stop being overhead and become a primary cost center. Explains why inference scaling plateaus on many-core cpus: the kernel memory path does not parallelize as well as the workload. Page zeroing is pure tax — security-required but bandwidth-consuming.
