# Wave: entry 4468 (2026-12-26)

## 4468. damon-based proactive reclaim achieves 38.58 percent memory saving with only 1.94 percent runtime overhead using 50ms per second time quota — kernel measurement — https://lore.landau.one/lkml/20211019150731.16699-13-sj@kernel.org/t/

- Grade: A- (kernel measurement)
- Bucket: linux-memory. The proactive reclaim positive evidence: gentle time-bounded reclaim saves 38 percent memory at 2 percent cost making proactive memory management viable when properly rate-limited — reclaim saves 38 percent. Gentle is cheap. Rate limiting key.
