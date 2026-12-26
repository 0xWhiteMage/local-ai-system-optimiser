# Wave: entry 4411 (2026-12-26)

## 4411. zone reclaim mode is beneficial only for latency-sensitive workloads perfectly sized to the node improving access 56 versus 68 nanoseconds but harmful for mixed workloads — measurement — https://lpc.events/event/19/contributions/2142/attachments/1813/3894/deprecating%20zone_reclaim_mode.pdf

- Grade: A (kernel maintainer measurement, LPC)
- Bucket: linux-memory. The narrow benefit zone documented: zone reclaim helps only perfectly-sized hpc workloads while harming databases and mixed workloads — benefit is narrow. Workload-shaped. Default off correct.
