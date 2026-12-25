# Wave: entry 2304 (2026-12-25)

## 2304. major page fault latency is kernel overhead not storage: page table walks, swap cache lookups, bookkeeping exceed disk io time on nvme — measurement methodology — https://doi.org/10.1109/ispass69572.2026.00022
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. The swap-latency decomposition overturns the default assumption: with modern nvme, the kernel's own fault-handling path dominates — readahead policy can unpredictably amplify latency. Faster storage doesn't fix slow paging because the bottleneck was never the storage. Directly relevant to swap-on-nvme configurations: expect kernel-limited not device-limited behavior.
