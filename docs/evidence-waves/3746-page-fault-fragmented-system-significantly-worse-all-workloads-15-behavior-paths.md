# Wave: entry 3746 (2026-12-26)

## 3746. page fault handling involves 15 distinct kernel behavior combinations with latencies significantly worse on fragmented systems for every workload measured: fault cost is system-state-dependent — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fault-cost state dependency documented: freshly-booted unfragmented systems represent best-case performance that degrades as systems age — fault latency is a function of fragmentation history not just workload. Memory management cost compounds with uptime. Fault handling is not a fixed cost.
