# Wave: entry 3723 (2026-12-26)

## 3723. memory reclaim degrades latency-critical services severely but priority-aware reclaim reduces p99 latency impact by up to 92 percent while improving throughput 4.75x: reclaim policy is a tail-latency variable — measurement — https://doi.org/10.1109/icpads60453.2023.00327

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The reclaim tail-latency magnitude documented: even services with sufficient resources degrade because reclaim machinery interferes — memory management policy shapes tail latency independent of capacity. Direct reclaim at only 2 percent of reclaims dominates allocation latency. Tail behavior is policy-controlled not resource-controlled.
