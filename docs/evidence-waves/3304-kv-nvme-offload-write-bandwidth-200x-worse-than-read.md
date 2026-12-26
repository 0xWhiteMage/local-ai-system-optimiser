# Wave: entry 3304 (2026-12-26)

## 3304. kv cache offload io is dominated by 128kib requests but write bandwidth averages 11.0 mib/s against 2.0 gib/s read: a 180x asymmetry — measurement — https://atlarge-research.com/pdfs/2025-cheops-llm.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The offload io asymmetry measured: kv offloading is fundamentally write-crippled — eviction traffic is 180x slower than the restoration path. Explains why offload designs fail at scale: the write side of the cache hierarchy cannot keep pace with generation. Model offloading does not saturate nvme but kv offloading hits write walls long before device limits.
