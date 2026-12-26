# Wave: entry 3250 (2026-12-26)

## 3250. sm utilization percentage depends on clock frequency during measurement while gpu utilization does not: production cluster data violates the expected ordering — measurement — https://dl.acm.org/doi/10.1145/3784828.3785156

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The utilization metric incoherence documented in production telemetry: the two standard utilization metrics can contradict each other because they measure different quantities — one time-based one cycle-based. Dvfs makes cycle-based metrics incomparable across time. Monitoring infrastructure built on these metrics inherits the confusion: utilization comparisons across frequency states are invalid.
