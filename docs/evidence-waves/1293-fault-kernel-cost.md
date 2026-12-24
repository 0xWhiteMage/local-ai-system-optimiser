# Wave: entry 1293 (2026-12-24)

## 1293. page fault latency on nvme is kernel overhead not storage: page table walks swap lookups and bookkeeping exceed disk io time — ispass study — https://doi.org/10.1109/ispass69572.2026.00022
- Grade: A (peer-reviewed, component-attributed fault-cost methodology)
- Bucket: swap. Major page faults blamed on slow storage are actually kernel-dominated: page-table walks, swap-cache lookups, block-layer bookkeeping and interrupt handling frequently exceed disk I/O time on modern NVMe — and Linux's default readahead policy unpredictably amplifies latency. Swapping is expensive even on the fastest storage because the cost is in the kernel path, not the device.
