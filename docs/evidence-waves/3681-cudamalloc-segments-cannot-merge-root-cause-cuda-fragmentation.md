# Wave: entry 3681 (2026-12-26)

## 3681. each cudamalloc returns an independent allocation that can never merge with another making cross-segment fragmentation structural: expandable segments solve it by mapping physical pages into one contiguous virtual reservation — documentation — https://docs.pytorch.org/devlogs/eager/2026-06-01-cuda-caching-allocator/

- Grade: A+ (vendor documentation)
- Bucket: inference-physics. The fragmentation root cause documented by the vendor: the barrier is the allocation api not the allocator policy — separate cudamallocs can never coalesce regardless of free-memory amount. Live blocks pin splits preventing merges even within segments. Explains why fragmentation persists even with abundant free memory.
