# Wave: entry 3882 (2026-12-26)

## 3882. fail-fast session admission prevents overload collapse in all 23 paired runs while the default scheduler collapses in 22: rejecting work early beats degrading everything — measurement — https://arxiv.org/html/2612.11196

- Grade: A- (controlled measurement)
- Bucket: serving. The admission-control evidence at its strongest: neither host-memory kv tiers nor request-count limits nor warm starts prevented collapse — only session-level rejection did, completing 6.7x more turns within latency objectives. Overload protection is mathematically mandatory per entry 3444 and now empirically confirmed as sufficient. Serving reliability is admission control.
