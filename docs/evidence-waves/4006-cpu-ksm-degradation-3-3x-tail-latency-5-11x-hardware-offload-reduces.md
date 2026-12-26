# Wave: entry 4006 (2026-12-26)

## 4006. cpu-based ksm degrades colocated applications 3.3x average with tail latency increases of 5-10.9x while hardware offload reduces impact to 1.6x: deduplication cost is contention-exported — measurement — https://doi.org/10.1109/lca.2025.3527458

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The ksm negative class replicated with mechanism: page comparison and checksumming consume cpu directly proportional to memory scanned making dedup a tax on neighbors — hardware offload shifts but does not eliminate the cost. Ksm remains negative for inference hosts. Confirmed experimental-negative.
