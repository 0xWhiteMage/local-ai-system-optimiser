# Wave: entry 1860 (2026-12-25)

## 1860. kernel memory placement thwarts compaction itself: unmovable kernel memory scattered by the allocator prevents contiguous-block assembly, and compaction can even induce more fragmentation — hugepage protection analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A- (peer-reviewed analysis)
- Bucket: memory-management. The compaction mechanism is structurally self-defeating on long-running systems: kernel memory placement is random relative to hugepage goals, so compaction success rates are low in most situations. Explains why proactive compaction delivers diminishing benefit over uptime — the unmovable scattering is the binding constraint, and more compaction effort cannot fix placement. Long-uptime inference servers accumulate this degradation invisibly until allocation latency spikes appear.
