# Wave: entry 2360 (2026-12-25)

## 2360. hugepage allocation failure happens despite adequate total free memory: fragmentation not capacity is the binding constraint — kernel documentation — https://www.kernel.org/doc/ols/2006/ols2006v1-pages-369-384.pdf
- Grade: A (kernel documentation)
- Bucket: memory-management. The fragmentation-index formalization at source: free memory is necessary but not sufficient — contiguity is the real constraint. Unusable-free-space index quantifies how much free memory cannot serve large allocations. Capacity monitoring that ignores fragmentation misses the binding constraint: a system can report ample free memory while being unable to allocate hugepages. Validates fragmentation-aware monitoring over simple free-memory thresholds.
