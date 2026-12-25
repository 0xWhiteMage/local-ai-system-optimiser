# Wave: entry 1923 (2026-12-25)

## 1923. autonuma is bimodal across applications: up to 0.26x improvement for some workloads and 0.72x degradation for others on the same hardware — gsa measurement across arm and x86 — https://dl.acm.org/doi/fullHtml/10.1145/3671016.3671380
- Grade: A- (systematic cross-platform measurement)
- Bucket: numa. The autonuma evidence base replicates again with the same shape: whether the default helps is application-dependent with large effects in both directions — redis-class workloads degrade up to 72% while compute-bound hpc improves. The kernel default cannot be right for everyone; the measured harm cases are exactly the latency-sensitive server workloads. Yet another replication of why dynamic numa correction stays advisory rather than recommended.
