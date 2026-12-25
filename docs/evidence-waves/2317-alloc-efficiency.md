# Wave: entry 2317 (2026-12-25)

## 2317. pytorch allocator memory efficiency varies 57-94 percent depending on configuration: fragmentation reduction can free up to 13.8 percent of gpu memory — measurement — https://arxiv.org/html/2507.16274v1
- Grade: A- (systematic measurement)
- Bucket: gpu-inference. The allocator-fragmentation magnitude quantified across training configurations: memory efficiency is configuration-dependent, not fixed. The gap between nominal and usable memory can exceed an eighth of the device. Capacity arithmetic must include allocator-dependent slack — the same model fits or doesn't depending on allocation patterns, not just total size.
