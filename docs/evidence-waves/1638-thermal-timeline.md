# Wave: entry 1638 (2026-12-24)

## 1638. thermal throttling is reactive and staged: first reduction 22 minutes into sustained inference at 98.5c, ttft reaches 2.43x after prolonged throttling, and frequency recovers only after restart — therme measurement — https://arxiv.org/abs/2610.00267
- Grade: A- (systematic measurement)
- Bucket: thermal. The full thermal timeline quantified: baseline frequencies hold while temperature climbs, throttling activates only after headroom is consumed, degradation compounds over 150 minutes, and clocks stick until restart. Sustained-load benchmark results depend on WHEN in the thermal timeline measurement happened — short benchmarks systematically overestimate sustained serving capacity on thermally constrained hardware.
