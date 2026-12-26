# Wave: entry 4123 (2026-12-26)

## 4123. cache coherence invalidations have higher performance impact than remote numa accesses: shared memory contention dominates placement effects on numa systems — measurement — https://arxiv.org/abs/2102.05204

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The numa cost inversion documented: cache coherence traffic from sharing matters more than remote access latency making memory layout optimization primarily a sharing problem not a placement problem — numa optimization is coherence optimization. Sharing hurts more than distance. False sharing dominates remote access.
