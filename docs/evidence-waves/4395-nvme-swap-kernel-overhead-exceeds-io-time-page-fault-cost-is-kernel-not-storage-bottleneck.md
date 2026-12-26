# Wave: entry 4395 (2026-12-26)

## 4395. kernel overhead from page table walks swap cache lookups block-layer bookkeeping and interrupt handling frequently exceeds time spent on disk io for nvme swap: page fault cost is kernel-dominated — measurement — https://doi.org/10.1109/ispass69572.2026.00022

- Grade: A- (peer-reviewed measurement, ISPASS)
- Bucket: linux-memory. The swap kernel overhead documented: nvme fault handling costs more in kernel bookkeeping than io making swap latency software-limited not device-limited — kernel dominates swap. Storage is fast. Software is slow.
