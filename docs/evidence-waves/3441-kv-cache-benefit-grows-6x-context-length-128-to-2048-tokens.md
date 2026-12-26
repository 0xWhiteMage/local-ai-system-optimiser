# Wave: entry 3441 (2026-12-26)

## 3441. kv cache speedup rises from 1.34x at 128 prompt tokens to 8.3x at 2048 tokens as avoided recomputation dominates: cache value scales with context length — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The cache-value scaling quantified: uncached runtime explodes past 30 seconds while cached stays near 4 — the cache is not optional at long context it is the difference between usable and unusable. Explains why kv eviction is catastrophic for agentic workloads: the recompute cost is the full context every time.
