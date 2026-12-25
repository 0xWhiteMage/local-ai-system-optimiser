# Wave: entry 2049 (2026-12-25)

## 2049. memory reclaim degrades latency-critical services even with sufficient resources: priority reclaim configuration reduces p99 up to 92 percent — controlled colocation measurement — https://doi.org/10.1109/icpads60453.2023.00327
- Grade: A- (controlled measurement)
- Bucket: memory-reclaim. Reclaim harm replicated with a key refinement: the degradation happens even when the lc service has enough memory — the reclaim process itself, not memory scarcity, is the interference. Adaptive watermark configuration is the mitigation. Confirms the watermark-scale-factor design space is latency-relevant and measurable.
