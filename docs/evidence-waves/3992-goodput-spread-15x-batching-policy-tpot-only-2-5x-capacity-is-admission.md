# Wave: entry 3992 (2026-12-26)

## 3992. serving goodput spreads 15.7x across engines driven by batching policy and kv efficiency while per-token latency varies only 2.5x: capacity differences are admission and memory not execution speed — measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: B+ (controlled measurement)
- Bucket: serving. The capacity decomposition documented: engines differ primarily in how many requests they admit not how fast they execute each token — memory efficiency translates into admission capacity which translates into goodput. Serving capacity is memory-shaped arithmetic. Execution speed is secondary.
