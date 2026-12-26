# Wave: entry 3405 (2026-12-26)

## 3405. kernel memory fallback steals pages from user-region blocks creating tainted blocks that compaction can never free: the irreparable-fragmentation mechanism is kernel interleaving — analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The fragmentation mechanism nailed at allocator level: a single kernel page pinned inside a contiguous region blocks hugepage formation forever — unmovable allocations are the seeds of irreversibility. Long-running systems accumulate tainted blocks monotonically. Explains why reclamation-driven fragmentation cannot be repaired by freeing memory.
