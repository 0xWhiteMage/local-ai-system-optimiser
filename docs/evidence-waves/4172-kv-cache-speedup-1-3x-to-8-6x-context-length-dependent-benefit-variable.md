# Wave: entry 4172 (2026-12-26)

## 4172. kv cache speedup ranges 1.34x at short context to 8.62x at long context: cache benefit is context-length-dependent making kv caching value proportional to prompt length not a constant — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: A- (controlled measurement)
- Bucket: serving. The cache benefit scaling documented: kv cache value grows with context length making caching benefits workload-dependent and short-context workloads nearly indifferent to cache quality — cache value is context-dependent. Long prompts need caching. Short prompts dont care.
