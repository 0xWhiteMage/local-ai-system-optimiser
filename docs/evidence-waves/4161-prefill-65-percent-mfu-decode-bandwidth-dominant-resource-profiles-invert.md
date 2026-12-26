# Wave: entry 4161 (2026-12-26)

## 4161. prefill achieves 65.7 percent compute utilization while decode is bandwidth-dominated across all workload lanes: gpu resource profiles invert completely between phases making single-metric optimization impossible — measurement — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download

- Grade: A- (controlled measurement)
- Bucket: serving. The phase resource inversion quantified: prefill saturates compute while decode saturates bandwidth making gpu utilization meaningless without phase context — serving optimization is phase-specific. Resource profiles are opposites. One gpu two bottlenecks.
