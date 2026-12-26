# Wave: entry 5558 (2026-12-26)

## 5558. transparent hugepage allocation fault latencies reach 5362 microseconds under fragmentation making compaction stalls millisecond scale and visible to interactive latency sensitive workloads — kernel maintainer measurement — https://lwn.net/Articles/776026/

- Grade: A (kernel maintainer measurement)
- Bucket: thp-evidence. The compaction stall scale exact: thp faults can stall 5 milliseconds making latency sensitive inference incompatible with fragmented thp allocation — kernel measured. read only advisory validated.
