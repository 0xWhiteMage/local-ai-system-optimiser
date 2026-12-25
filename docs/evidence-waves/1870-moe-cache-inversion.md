# Wave: entry 1870 (2026-12-25)

## 1870. moe expert cache residency inverts: increasing the slot pack from 32 to 64 reduced misses 31 percent but LOWERED throughput because resident memory displaced useful file-cache pages and increased disk traffic — slotbank m4 measurement — https://doi.org/10.2139/ssrn.7404578
- Grade: A- (controlled measurement on unified memory)
- Bucket: memory-management. The cache-size optimum is interior not maximal: every gigabyte of expert cache is a gigabyte taken from the page cache that feeds the same workload. On unified memory the competition is direct — accelerator residency fights the os file cache for the same dram. Miss rate is the wrong metric: end-to-end throughput includes the displacement cost. Another interior-optimum measurement reinforcing no-universal-configuration.
