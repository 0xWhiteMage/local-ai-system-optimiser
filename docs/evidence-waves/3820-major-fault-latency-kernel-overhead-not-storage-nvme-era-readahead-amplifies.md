# Wave: entry 3820 (2026-12-26)

## 3820. major page fault latency on nvme-backed systems is dominated by kernel overhead — page table walks, swap cache lookups, block bookkeeping and interrupts exceed disk io time — measurement — https://doi.org/10.1109/ispass69572.2026.00022

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fault-cost attribution overturned: storage is rarely the bottleneck on modern systems and default readahead unpredictably amplifies latency — kernel redesign matters more than faster disks for swap-backed paths. Memory-management overhead is now first-order. Kernel path optimization is the remaining lever.
