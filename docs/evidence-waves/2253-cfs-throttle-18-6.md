# Wave: entry 2253 (2026-12-25)

## 2253. cfs quota throttling consumes 18.6 percent of execution time with 10ms period: bandwidth control throttles even under quota — measurement — https://doi.org/10.1109/sbac-pad55451.2022.00044
- Grade: A- (controlled measurement)
- Bucket: containers. The cpu-cap mechanism cost quantified: cfs bandwidth control creates throttling stalls even when the workload fits within quota — period granularity means bursty threads hit the ceiling mid-period and stall. Inference containers with cpu limits pay latency costs invisible to utilization metrics. Corroborates the cgroup detection advisory with mechanism detail.
