# Wave: entry 4982 (2026-12-26)

## 4982. proactive compaction has non-trivial system-wide impact moving pages of different processes causing latency spikes in unsuspecting applications documented in kernel documentation — kernel documentation — https://docs.kernel.org/admin-guide/sysctl/vm.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The compaction collateral documented: memory compaction latency-spikes uninvolved applications making aggressive compaction settings dangerous for latency-sensitive co-tenants — documented harm. default 20. careful above 80.
