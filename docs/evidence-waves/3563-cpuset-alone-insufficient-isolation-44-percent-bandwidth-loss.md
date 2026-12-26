# Wave: entry 3563 (2026-12-26)

## 3563. cpuset partitioning alone leaves real-time applications losing 44 percent of memory bandwidth to co-runner interference because shared caches and dram banks are unaffected: memory-level isolation needs bank partitioning not just core partitioning — measurement — https://www.ittc.ku.edu/~heechul/papers/memguard-palloc-rtlws14.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The cpuset isolation gap quantified: core partitioning addresses scheduling but not the memory system — interference travels through shared cache banks and dram channels invisible to cpusets. Frame rate drops 52 percent rtt inflates 14x under cpuset-only isolation. Memory partitioning is a separate dimension needing separate mechanisms.
