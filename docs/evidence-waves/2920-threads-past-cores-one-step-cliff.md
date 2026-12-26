# Wave: entry 2920 (2026-12-26)

## 2920. once threads exceed physical cores scheduling overhead jumps 126.7x and p99 latency 6.4x in a single step identically across isa variants — co-located inference measurement — https://doi.org/10.5753/eradse.2026.32781

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The physical-core boundary is a step function not a slope: one additional thread past the core count multiplies scheduling overhead over a hundredfold. Before that boundary, co-located throughput already degrades up to 49 percent through stall time rather than bandwidth exhaustion — dram bandwidth never saturates. Both boundaries matter: capacity-plan on cores, not bandwidth, and never cross the physical count.
