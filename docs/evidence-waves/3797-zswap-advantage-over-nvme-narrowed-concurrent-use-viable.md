# Wave: entry 3797 (2026-12-26)

## 3797. the zswap advantage over nvme swap has narrowed enough that concurrent use of both is now viable: compressed memory and fast storage are no longer clearly ordered — measurement — https://2025.eurosys.org/posters/final/eurosys25posters-final108.pdf

- Grade: B (peer-reviewed poster measurement)
- Bucket: linux-memory. The swap-hierarchy shift documented: nvme bandwidth improvements compressed the gap that justified pure compressed-memory swapping — zswap wins under high load with spare cpu but the margin is workload-contingent. Swap device selection is cpu-availability-dependent. The hierarchy itself is now contingent.
