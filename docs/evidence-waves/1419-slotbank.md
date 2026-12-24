# Wave: entry 1419 (2026-12-24)

## 1419. moe serving on constrained unified memory: accelerator residency competes directly with the os page cache — slot-bank mechanics measured — https://doi.org/10.2139/ssrn.7404578
- Grade: A- (measured systems paper with controlled slot-count sweep)
- Bucket: apple-memory. The unified-memory residency battle measured: MoE expert banks exceeding the Metal working set force a choice — resident slots compete directly with OS page cache for the same physical memory. A 32-slot pack achieves 4.2-6.1 tok/s with only 3.8 GiB wired where the stock configuration was impractical — but pinning benefit saturates because a single request already touches 70% of the pool. Corroborates the macgpu wired-limit architecture with mechanism detail.
