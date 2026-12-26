# Wave: entry 3389 (2026-12-26)

## 3389. enabling auto-numa improves some workloads up to 0.26x while degrading others up to 0.72x with redis worst: the direction of the balancing decision is workload-dependent — measurement — https://dl.acm.org/doi/fullHtml/10.1145/3671016.3671380

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The numa-balancing no-universal-answer replicated at the highest stakes yet: the same kernel feature is a quarter-speedup for one workload and a near-halving for another. Thread count changes the sign — llc contention mediates. No static configuration serves both classes; validates read-only numa posture.
