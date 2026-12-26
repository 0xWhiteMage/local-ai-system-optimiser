# Wave: entry 5858 (2026-12-26)

## 5858. nvidia shipped nvme interrupt coalescing service on dgx spark inflates qd1 random read latency from 53.5 to 197.6 microseconds nearly 4x with operators masking the service after controlled ab measurement making a vendor default measurably harmful for latency sensitive io — controlled ab measurement — https://github.com/evanwtf/local-llm/blob/main/docs/dgx-spark-nvme-coalescing.md

- Grade: B+ (controlled A/B measurement)
- Bucket: gb10-evidence. Vendor default harm measured: stock nvme coalescing quadruples small read latency affecting model loading and mmap io making detection of coalescing state a worthwhile read only addition — vendor defaults not always optimal.
