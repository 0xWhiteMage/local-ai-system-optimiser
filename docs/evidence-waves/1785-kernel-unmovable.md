# Wave: entry 1785 (2026-12-25)

## 1785. compaction fails because kernel memory is unmovable: stock kernel memory placement thwarts compaction progress and can induce more fragmentation depending on fallback placement — protecting huge pages analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. Why compaction has limited success in production: unmovable kernel allocations physically block contiguous region formation, and allocator fallback behavior can spread the pollution. Explains the Meta fleet fragmentation numbers mechanistically — fragmentation is not just workload randomness but structural kernel-user interaction. Hugepage allocation success at scale requires placement protection, not just compaction.
