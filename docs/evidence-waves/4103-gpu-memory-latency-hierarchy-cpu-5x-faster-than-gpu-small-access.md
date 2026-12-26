# Wave: entry 4103 (2026-12-26)

## 4103. cpu memory latency is 1ns at cache level versus gpu 57ns and 236 versus 333ns at memory level: latency-bound tasks belong on cpu making latency-sensitive dispatch host-cpu work — measurement — https://arxiv.org/abs/2508.12743

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The cpu-gpu latency asymmetry quantified: cpu memory access is roughly 5x faster than gpu across the hierarchy making latency-critical operations inherently host-cpu work — dispatch overhead is minimized by keeping latency-sensitive paths on cpu. Latency is cpu territory. Gpu is bandwidth not latency.
