# Wave: entry 2813 (2026-12-26)

## 2813. numa balancing off improves database p99.9 latency 11.7 to 6.8ms but costs batch workloads 2-5 percent throughput: direction of benefit inverts with workload class — worked example measurement — https://www.bigiron.cc/guides/numa-balancing-and-when-to-turn-it-off

- Grade: B+ (controlled measurement)
- Bucket: numa. The numa-balancing debate resolved as workload classification: latency-sensitive services gain tail predictability with it off, throughput-oriented batch loses with it off — both measurements correct. Guidance must be conditional on what the host does, and mixed workloads need selective pinning rather than any global setting. Another confirmation that kernel defaults cannot serve both classes.
