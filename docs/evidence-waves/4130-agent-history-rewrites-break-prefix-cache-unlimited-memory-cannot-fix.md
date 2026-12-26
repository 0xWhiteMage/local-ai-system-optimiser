# Wave: entry 4130 (2026-12-26)

## 4130. agent history rewrites break prefix cache reuse even with unlimited cache memory: cache effectiveness is limited by context mutation not capacity for agent workloads — measurement — https://arxiv.org/abs/2612.11419

- Grade: A- (production trace measurement)
- Bucket: serving. The cache mutability limit documented: prefix caching assumes append-only prompts but agents rewrite history making cache size irrelevant for a class of misses — agent cache effectiveness is behavior-determined not capacity-determined. Rewrites defeat caches. Append-only is the cache contract.
