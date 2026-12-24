# Wave: entry 1619 (2026-12-24)

## 1619. io scheduler choice is a latency-throughput tradeoff measured per workload shape: kyber read latency costs 50.9 percent write throughput — configuration space exploration — https://doi.org/10.1145/3629527.3651416
- Grade: A (peer-reviewed systematic exploration)
- Bucket: storage. Even within one scheduler, configuration is zero-sum: Kyber's low-read-latency setting costs half of write throughput. The right scheduler and configuration depend on whether the workload is latency-sensitive small-IO or throughput-bound large-IO — and whether CPU or device is the bottleneck. No universal IO scheduler recommendation survives measurement.
