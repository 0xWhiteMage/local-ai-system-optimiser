# Wave: entry 2944 (2026-12-26)

## 2944. eevdf improves tail latencies for latency-sensitive control-plane workloads but shows minor median latency regressions in some cases versus cfs — controlled comparison — https://www.diva-portal.org/smash/get/diva2:1884324/FULLTEXT01.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-scheduler. The scheduler trade-shape replicated: eevdf redistributes rather than eliminates latency — tails improve, medians can regress. Scheduler selection is a latency-shape choice, not a speed choice: workloads that care about tails gain, workloads that care about throughput or medians may lose. No universal scheduler configuration because no universal latency objective exists.
