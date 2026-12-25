# Wave: entry 2365 (2026-12-25)

## 2365. strix halo gpu bandwidth demand squeezes out cpu: memory latency passes 300ns under extreme gpu load versus 140ns baseline — measured — https://chipsandcheese.com/p/strix-halos-memory-subsystem-tackling
- Grade: A- (hardware measurement)
- Bucket: amd-inference. The unified-memory contention quantified on strix halo: gpu bandwidth demand directly inflates cpu memory latency — the shared fabric is a zero-sum resource under load. Cpu activity during gpu inference degrades both sides. Cross-platform replication of the gb10 memory-is-the-shared-ceiling finding: unified memory is a contention architecture, and minimizing concurrent memory activity is the free win.
