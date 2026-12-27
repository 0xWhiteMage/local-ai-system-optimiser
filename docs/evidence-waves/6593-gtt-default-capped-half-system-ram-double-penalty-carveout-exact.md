# Wave: entry 6593 (2026-12-26)

## 6593. measured analysis finds the default gtt pool capped at half of system ram meaning bios carveout increases doubly penalize gpu memory by shrinking both system memory and the gtt cap making ttm tuning mandatory for the small carveout path — reproducible user measurement — https://github.com/humedini/z13-strix-halo-llm/blob/main/docs/01-hardware.md

- Grade: B (reproducible user measurement)
- Bucket: amdmem evidence: the gtt half system ram default explains why carveout increases doubly hurt and why ttm tuning is required for the vendor recommended path — amdmem evidence.
