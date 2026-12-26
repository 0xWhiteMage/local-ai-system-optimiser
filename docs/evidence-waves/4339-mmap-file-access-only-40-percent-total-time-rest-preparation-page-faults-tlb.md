# Wave: entry 4339 (2026-12-26)

## 4339. memory mapped file io spends only 40 percent of total time on actual file access with the rest consumed by page fault handling and tlb misses: mmap overhead dominates the data transfer it enables — measurement — https://www.usenix.org/system/files/conference/hotstorage17/hotstorage17-paper-choi.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The mmap overhead composition quantified: page faults and tlb misses cost more than the io itself making mmap efficiency kernel-overhead-determined — overhead exceeds io. Faults dominate. mmap is not free io.
