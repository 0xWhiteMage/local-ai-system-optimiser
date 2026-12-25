# Wave: entry 2495 (2026-12-25)

## 2495. standard malloc tuning variables do not close the python rss gap: malloc trim threshold and arena max tested insufficient — production measurement — https://www.refine.ink/blog/jemalloc-fragmentation
- Grade: B (production measurement)
- Bucket: memory-management. The folk remedies measured inadequate: common environment-variable advice doesn't fix allocator retention. Memory-management folk wisdom fails measurement again. The effective fix is allocator replacement, not tuning — engine/deployment-level decision outside os-tuning scope but important user-facing advisory evidence.
