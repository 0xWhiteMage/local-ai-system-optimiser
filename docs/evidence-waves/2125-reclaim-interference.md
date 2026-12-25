# Wave: entry 2125 (2026-12-25)

## 2125. os memory reclaim degrades latency-critical services even when memory is available: priority reclaim reduces p99 latency 92 percent and improves throughput 4.75x — controlled measurement — https://doi.org/10.1109/icpads60453.2023.00327
- Grade: A- (controlled measurement)
- Bucket: memory-management. Reclaim as an interference channel quantified: the kernel's memory management itself is a noisy neighbor to co-located latency-critical work — independent of actual memory pressure. Priority page swapping plus adaptive watermarks nearly eliminate it. Explains inference latency degradation on shared hosts that pure capacity planning cannot predict.
