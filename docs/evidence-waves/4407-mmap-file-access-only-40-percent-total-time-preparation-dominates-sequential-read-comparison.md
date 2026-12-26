# Wave: entry 4407 (2026-12-26)

## 4407. memory mapped file io spends only about 40 percent of total time on actual file access with the rest preparing page tables and handling faults making mmap preparation-dominated — measurement — https://www.usenix.org/system/files/conference/hotstorage17/hotstorage17-paper-choi.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The mmap preparation overhead documented: page table construction and fault handling consume most mmap time making memory mapping an upfront cost not a free optimization — mmap is preparation. Access is minority. Setup dominates.
