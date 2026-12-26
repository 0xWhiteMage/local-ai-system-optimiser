# Wave: entry 3225 (2026-12-26)

## 3225. scheduling turnaround time is hyper-sensitive to time slice: 1ms round-robin slices reduce turnaround 74 percent versus eevdf for serverless workloads while 100ms slices worsen it disproportionately — measurement — https://doi.org/10.1145/3838177.3841724

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-scheduler. The quantum sensitivity quantified: the same workload swings nearly 4x in turnaround purely from slice duration — preemption granularity is a first-order latency variable invisible in throughput. No universal slice exists because the tradeoff is workload-arrival-shaped. The default scheduler embodies one point in a wide tradeoff space.
