# Wave: entry 1934 (2026-12-25)

## 1934. model loading strategy optimum is a memory-pressure-ratio function: mmap wins at moderate pressure (29.8 percent load time, 26.6 percent ttft), streaming collapses to 0.64 tok/s, cached costs 128 percent rss — dynamic loader measurement — https://doi.org/10.1109/eecsi71504.2026.11801577
- Grade: A- (controlled cross-hardware measurement)
- Bucket: io-storage. No universal loading strategy: the best choice depends on the ratio of model size to free memory, computable at startup. The failure modes are extreme — streaming under pressure collapses throughput 50x, caching doubles memory footprint. Loading is a capacity-planning decision with a computable answer, not a universal default. Validates the mmap-misuse advisories with a quantified trade space.
