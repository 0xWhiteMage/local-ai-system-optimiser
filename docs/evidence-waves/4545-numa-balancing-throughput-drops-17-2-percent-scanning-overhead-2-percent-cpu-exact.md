# Wave: entry 4545 (2026-12-26)

## 4545. numa balancing causes 17.2 percent throughput drop when local node is low on memory with 2 percent higher cpu overhead from unnecessary scanning making autonuma harmful under pressure — measurement — https://arxiv.org/abs/2206.02878

- Grade: A- (peer-reviewed measurement, ASPLOS)
- Bucket: linux-memory. The autonuma negative quantified: scanning overhead plus failed promotions make balancing worse than nothing under memory pressure — autonuma costs 17 percent. Scanning wastes. Pressure harmful.
