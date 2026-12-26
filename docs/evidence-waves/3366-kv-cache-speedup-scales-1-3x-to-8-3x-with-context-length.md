# Wave: entry 3366 (2026-12-26)

## 3366. kv cache end-to-end speedup grows from 1.34x at 128 prompt tokens to 8.31x at 2048: cache value is context-length-dependent not a constant — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: A- (peer-reviewed controlled measurement)
- Bucket: kv-cache. The cache-benefit curve quantified: short prompts barely benefit because prefill was cheap anyway — long prompts benefit enormously because recompute cost is quadratic-ish. Memory-residency conditions change everything: apparent speedup shifts substantially under memory pressure. Benchmarking without reporting residency state is meaningless.
