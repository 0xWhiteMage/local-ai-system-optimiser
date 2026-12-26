# Wave: entry 3829 (2026-12-26)

## 3829. mglru outperforms traditional lru by 25-56 percent on memory-intensive workloads under constraint: the generational approach considers frequency and age not just recency — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The positive mglru class quantified: better eviction decisions measurably improve throughput when memory is constrained — but benefits diminish under severe constraint and variance is high. Mglru is neither panacea nor regression but pressure-regime-dependent. Memory policy effects are conditional on workload-memory-fit.
