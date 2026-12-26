# Wave: entry 3668 (2026-12-26)

## 3668. the assumption that the default memory tier has lower latency is false under load: access latency with multiple in-flight requests significantly exceeds hardware specs so placement must account for congestion not specs — measurement — https://www.cs.cornell.edu/~ragarwal/pubs/colloid.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiered-placement inversion documented: the hottest pages packed in the default tier congest it making its effective latency worse than the alternate tier — hardware-specified latency is the empty-system number. Load-dependent latency means optimal placement is dynamic. Another static-assumption failure in memory management.
