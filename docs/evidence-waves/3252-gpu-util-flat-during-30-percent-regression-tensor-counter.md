# Wave: entry 3252 (2026-12-26)

## 3252. production postmortem: 30 percent throughput loss from a cuda driver update while headline gpu utilization stayed in the high 80s — only the tensor pipe counter moved — incident — https://www.spheron.network/blog/we-lost-30-tensor-core-utilization-to-a-cuda-driver-update-a/

- Grade: B+ (production incident analysis)
- Bucket: measurement. The monitoring blind spot documented in production: gpu-util can remain saturated through a third of throughput disappearing — it measures kernel occupancy not useful work. Dashboards alerting on utilization missed the regression entirely; pipe-level counters caught it. Another replication that utilization is not throughput and inference monitoring requires work-based metrics.
