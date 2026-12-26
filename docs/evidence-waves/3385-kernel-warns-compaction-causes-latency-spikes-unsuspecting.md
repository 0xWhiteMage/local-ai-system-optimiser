# Wave: entry 3385 (2026-12-26)

## 3385. kernel documentation warns compaction has non-trivial system-wide impact moving pages of different processes and causing latency spikes in unsuspecting applications — vendor documentation — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The compaction externality admitted in official docs: memory management work lands on applications that never asked for hugepages — background compaction is a system-wide latency tax. Extreme proactiveness values cause excessive activity. Validates conservative compaction defaults: the kernel itself warns the machinery is not free.
