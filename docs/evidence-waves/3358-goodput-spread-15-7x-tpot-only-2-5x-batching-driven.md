# Wave: entry 3358 (2026-12-26)

## 3358. peak goodput ranges 0.9 to 19.9 requests per second — a 15.7x spread driven almost entirely by batching policy and kv efficiency while per-token latency varies only 2.5x — measurement — https://www.ijisae.org/index.php/IJISAE/article/download/8406/7391/14037

- Grade: B+ (controlled measurement)
- Bucket: serving. The variance decomposition documented: serving engines differ far more in capacity than in per-token speed — the throughput story is scheduling while the latency story is hardware. Engine selection affects how many users share the machine more than how fast any single user is served. Capacity and latency are separate engineering axes.
