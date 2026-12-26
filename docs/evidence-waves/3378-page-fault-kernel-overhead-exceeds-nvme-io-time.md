# Wave: entry 3378 (2026-12-26)

## 3378. kernel overhead from page table walks swap cache lookups and bookkeeping frequently exceeds disk io time on nvme swap: storage is blamed for kernel cost — measurement — https://doi.org/10.1109/ispass69572.2026.00022

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The swap-latency misattribution documented: on fast storage the kernel path is the bottleneck — page faults cost more in software than in hardware. Faster ssds stop helping because the kernel consumes the gains. Explains why memory pressure hurts even with nvme swap: the fault path itself is the wall.
