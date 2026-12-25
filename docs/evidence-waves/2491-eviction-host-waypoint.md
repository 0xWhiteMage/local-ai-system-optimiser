# Wave: entry 2491 (2026-12-25)

## 2491. unified memory eviction path hardcoded through host memory: gpu gpu migration spans three memory locations under oversubscription — driver analysis — https://dl.acm.org/doi/10.1145/3632953
- Grade: A- (driver analysis)
- Bucket: memory-management. The eviction-cost mechanism: host memory is the mandatory waypoint even for gpu-to-gpu migration — oversubscribed traffic triples its latency path. Architectural constraint, not tunable: the only fix is not oversubscribing. Capacity planning evidence with mechanism.
