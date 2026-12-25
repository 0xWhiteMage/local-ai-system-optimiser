# Wave: entry 2543 (2026-12-25)

## 2543. tiered memory promotion thrashing: when working set exceeds fast tier capacity tpp and nomad throughput collapses below the no migration baseline — ping pong promotions — adaptive scan pause recovers — measurement — https://doi.org/10.1145/3748522.3779819
- Grade: A- (controlled measurement)
- Bucket: memory-management. Tiering automation inverted at capacity overflow: the mechanism continually evicts and refaults pages, and throughput drops below doing nothing at all. Memory-tiering automation has a pathological regime exactly where it's needed most — when memory is oversubscribed. Supports the memory-automation-skepticism evidence with a second workload-dependent inversion.
