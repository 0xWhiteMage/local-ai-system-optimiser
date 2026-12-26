# Wave: entry 3727 (2026-12-26)

## 3727. ksm deduplication saves around 50 percent memory for io-bound workloads with little overhead but cpu-bound workloads gain little while paying runtime cost: deduplication value is workload-class-dependent — measurement — https://doi.org/10.1109/ispa.2011.31

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The deduplication tradeoff quantified: static sharing (identical vm images) is universally effective but dynamic sharing during execution depends on what the workload writes — cpu-bound work produces unique pages making scan cost pure overhead. Ksm configuration requires workload-specific tuning with no universal optimum. Deduplication is not free memory.
