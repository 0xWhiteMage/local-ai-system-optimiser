# Wave: entry 2556 (2026-12-25)

## 2556. interrupt coalescing halves small message rate when disabled but sleeping cores cost microseconds per interrupt: measured mpi latency tradeoff — cluster computing measurement — https://doi.org/10.1109/clustr.2009.5289165
- Grade: B+ (controlled measurement)
- Bucket: network. The interrupt-latency-cpu tradeoff quantified at the mechanism level: coalescing is necessary for rate but costs latency; core sleep states cost microseconds per interrupt wake; scattered interrupt processing causes cache bouncing. Network configuration is a three way tradeoff — rate, latency, cpu — with no dominant setting. Distributed inference cluster networking inherits all of it.
