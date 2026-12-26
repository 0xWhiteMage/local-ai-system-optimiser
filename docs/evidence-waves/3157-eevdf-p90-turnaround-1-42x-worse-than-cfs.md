# Wave: entry 3157 (2026-12-26)

## 3157. eevdf 90th percentile turnaround is 1.42x longer than cfs in serverless workloads: the scheduler replacement regressed tail latency while trading fairness — measurement — https://doi.org/10.1145/3838177.3841724

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-scheduler. The kernel scheduler regression measured: the default linux scheduler change in 6.6 traded tail latency for fairness properties that do not dominate serving workloads — lag evaporation additionally breaks io-depth fairness. Kernel defaults keep moving without converging on inference-optimal behavior. Validates scheduler-awareness in serving tuning.
