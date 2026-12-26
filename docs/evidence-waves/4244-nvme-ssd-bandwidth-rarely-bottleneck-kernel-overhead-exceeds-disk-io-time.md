# Wave: entry 4244 (2026-12-26)

## 4244. nvme ssd bandwidth is rarely the bottleneck for page faults because kernel overhead from page table walks and bookkeeping exceeds disk io time: kernel is the bottleneck not storage — measurement — https://uu.diva-portal.org/smash/get/diva2:2047096/FULLTEXT01.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The kernel overhead dominance documented: page fault latency is kernel-dominated not storage-dominated making faster storage unable to fix page fault performance — kernel is the bottleneck. Storage is fast enough. Software overhead dominates.
