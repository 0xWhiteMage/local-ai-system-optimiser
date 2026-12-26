# Wave: entry 4385 (2026-12-26)

## 4385. a single core achieves 70-90 percent of hardware peak memory bandwidth and per-core read bandwidth is largely independent of concurrent core count: memory bandwidth is per-core saturated early — measurement — https://www.osti.gov/servlets/purl/983232

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The per-core bandwidth documented: few cores saturate memory controllers making memory bandwidth a scarce shared resource even at low thread counts — bandwidth saturates early. Cores overprovision. Memory is scarce.
