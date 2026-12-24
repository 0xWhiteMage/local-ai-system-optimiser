# Wave: entry 1452 (2026-12-24)

## 1452. mmap default is slower than read for sequential access: per-page faults cost 11 percent and tlb misses dominate — memory-mapped io analysis — https://usenix.org/system/files/conference/hotstorage17/hotstorage17-paper-choi.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: mmap. The mmap performance illusion measured: default mmap is SLOWER than read() for sequential file access (1.42s vs 1.06s for 4GB) — per-page fault handling costs 11% and TLB-miss storms dominate the rest. MAP_POPULATE prefaulting fixes both, making mmap fastest. Model-loading paths using lazy mmap pay hidden per-page costs — explaining part of the cold-start budget decomposition.
