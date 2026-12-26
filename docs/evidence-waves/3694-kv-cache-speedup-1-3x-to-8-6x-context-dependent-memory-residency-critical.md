# Wave: entry 3694 (2026-12-26)

## 3694. kv caching speedup ranges from 1.34x at short context to 8.31x at long context with apparent benefit changing substantially under memory pressure: meaningful benchmarking requires reporting residency — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The cache-benefit context dependence documented: caching converts compute into memory traffic so its value scales with how much compute it avoids — short prompts gain little long prompts gain much. Memory pressure changes the benefit because cache misses cost more. Benchmark comparisons without residency reporting are meaningless.
