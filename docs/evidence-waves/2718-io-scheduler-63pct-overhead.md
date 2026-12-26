# Wave: entry 2718 (2026-12-26)

## 2718. linux io schedulers introduce 63.4 percent performance overhead on million-iops nvme: cpu is the primary storage-stack bottleneck, kyber and bfq deliver 99.3 percent lower p99 under interference — 23 observations systematic characterization — https://atlarge-research.com/pdfs/2024-io-schedulers.pdf

- Grade: A- (peer-reviewed systematic characterization)
- Bucket: storage-io. The scheduler trade space mapped at modern speeds: no scheduler wins uncontended throughput because scheduling itself costs cpu — the bottleneck is the host cpu not the flash — while under multi-tenant interference the fairness schedulers buy two orders of magnitude of tail latency. Scheduler choice is a contention-expectation decision: inference hosts streaming models uncontended want none, shared hosts want kyber — the operating-point finding replicated at the io layer with mechanism (cpu-bound storage stack).
