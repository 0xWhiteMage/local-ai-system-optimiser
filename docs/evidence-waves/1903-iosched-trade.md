# Wave: entry 1903 (2026-12-25)

## 1903. io scheduler none is the right nvme default but kyber protects tail latency under mixed loads: scheduling overhead measurable at qd1 on ultra-low-latency devices — characterization study — https://doi.org/10.1145/3629526.3645053
- Grade: A- (controlled 3.4m-iops measurement)
- Bucket: io-storage. The io scheduler trade space mapped at modern speeds: none has the lowest overhead and wins uncontended throughput, but under mixed read/write load the latency-sensitive schedulers protect read tails at throughput cost. The default none is correct for inference model loading (pure sequential burst) — consistent with existing posture — while database-style mixed workloads are where scheduler choice matters. Hardware-dependence again: ull devices shift the balance toward none.
