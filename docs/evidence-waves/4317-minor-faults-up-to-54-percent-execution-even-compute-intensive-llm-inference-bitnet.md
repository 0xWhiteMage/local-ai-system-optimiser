# Wave: entry 4317 (2026-12-26)

## 4317. minor page faults consume up to 54 percent of execution time and 18 percent of energy even in compute-intensive llm inference workloads: fault handling is a first-order cost across all workload types — measurement — https://arxiv.org/html/2607.14789

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The fault cost universality documented: even llm inference spends major time in fault handling making memory management overhead workload-independent — faults cost everywhere. Compute-bound is not exempt. Memory management is overhead.
