# Wave: entry 4225 (2026-12-26)

## 4225. kv cache consumes 160 times more memory than model weights at batch-16 262k context: memory demand is cache-dominated at scale making weight optimization irrelevant for long-context serving — measurement — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2026/EECS-2026-175.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The kv dominance quantified: cache memory dwarfs weight memory at scale making memory optimization entirely cache-focused for long-context workloads — weights are negligible. Cache is everything. Memory is cache.
