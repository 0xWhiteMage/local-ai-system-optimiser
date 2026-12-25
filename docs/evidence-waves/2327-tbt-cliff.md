# Wave: entry 2327 (2026-12-25)

## 2327. tbt tail latency jumps discontinuously at instance-count thresholds: 4-6x p99 increase at the transition — scheduling regime change — measurement — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (controlled measurement)
- Bucket: cpu-inference. Latency degradation is nonlinear in co-location density: a regime boundary where tail behavior collapses. Capacity planning by mean throughput misses the cliff — tail latency is the binding constraint and it fails suddenly. Matches the capacity-cliff serving evidence at the os level: headroom is tail insurance.
