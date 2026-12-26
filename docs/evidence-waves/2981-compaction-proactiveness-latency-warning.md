# Wave: entry 2981 (2026-12-26)

## 2981. kernel documentation warns proactive compaction has non-trivial system-wide impact causing latency spikes in unsuspecting applications as pages move: the cure moves other peoples memory — kernel documentation — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The official warning against the obvious fix: proactive compaction trades allocation stalls for unpredictable latency in unrelated processes — the cost is externalized to bystanders. Explains why compaction tuning cannot be a universal recommendation: it redistributes latency from the allocator to the innocent. Validates read-only compaction detection over compaction tuning mutation.
