# Wave: entry 4721 (2026-12-26)

## 4721. legacy reclaim spends 45 percent of kswapd cpu walking page tables with poor locality while mglru differential scans cut kswapd cpu 51 percent and psi 52 percent on real workloads — measurement — https://lwn.net/Articles/849415/

- Grade: A- (kernel maintainer measurement)
- Bucket: linux-memory. The reclaim cost exact: nearly half of reclaim cpu was metadata walking not reclaiming making scan efficiency the reclaim bottleneck — 45% walking. mglru halves cpu. kernel-version-determined.
