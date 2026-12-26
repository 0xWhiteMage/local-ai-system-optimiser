# Wave: entry 4205 (2026-12-26)

## 4205. decode shows 56.2 percent higher dram utilization and 58.5 percent lower l2 hit rates than prefill: the memory system behavior completely inverts between phases making optimization phase-specific — measurement — https://arxiv.org/abs/2512.01644

- Grade: A- (controlled measurement)
- Bucket: serving. The phase memory inversion quantified: dram utilization rises while cache hit rates collapse moving from prefill to decode confirming the memory system operates in opposite regimes — phases are memory-system opposites. Cache helps prefill. Bandwidth limits decode.
