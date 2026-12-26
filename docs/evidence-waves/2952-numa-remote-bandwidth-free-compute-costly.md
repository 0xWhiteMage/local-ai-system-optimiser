# Wave: entry 2952 (2026-12-26)

## 2952. remote numa placement costs stream bandwidth under 1 percent but dense matrix multiplication 13.9 percent: bandwidth benchmarks miss the real numa penalty entirely — controlled measurement on epyc — https://arxiv.org/abs/2608.11533

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The bandwidth-latency divergence quantified on real hardware: stream-type bandwidth is nearly placement-insensitive because the interconnect has capacity, but latency-sensitive compute loses 14 percent — numa cost lives in latency not bandwidth. All bandwidth-based numa assessments are measuring the wrong quantity. Explains why numa effects are workload-class-dependent: streaming tolerates, compute suffers.
