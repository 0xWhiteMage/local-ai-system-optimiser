# Wave: entry 6244 (2026-12-26)

## 6244. production mooncake incident finds long term pinned memory causing every thp fault to repeat failed compaction making registration take 38 minutes for 1.5tb making thp plus pinned memory a production stall hazard — production incident — https://kernelthread.org/series/20261001-bug-mm-thp-async-compact-defer-b83351bfb25d

- Grade: A- (production incident)
- Bucket: linux-evidence. Thp hazard production confirmed: pinned memory interaction causes repeated compaction stalls validating madvise over always — thp evidence hardened.
