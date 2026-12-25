# Wave: entry 1944 (2026-12-25)

## 1944. mglru wins under memory pressure but gains are workload-dependent: gups +56 percent, memcached/redis/pagerank +43.5 percent at mid pressure — frequency-awareness beats recency — systematic evaluation — https://doi.org/10.1145/3731599.3767537
- Grade: A- (systematic multi-workload measurement)
- Bucket: memory-management. The reclaim-policy generation improvement quantified: mglru's frequency-aware generational design outperforms 2q-lru substantially under pressure — the kernel default improved meaningfully in 6.x. But the gains concentrate under memory constraint; at low pressure differences vanish. Reclaim policy matters only when memory is scarce — for inference hosts the answer remains capacity planning first, with mglru a better safety net than its predecessor.
