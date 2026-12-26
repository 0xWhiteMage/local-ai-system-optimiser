# Wave: entry 2760 (2026-12-26)

## 2760. glibc malloc rarely benefits from transparent huge pages: linaro developer assessment on libc-help — allocator-level counterpoint to hugepage backing — upstream discussion — https://sourceware.org/pipermail/libc-help/2024-July/006718.html

- Grade: B+ (upstream developer assessment)
- Bucket: linux-memory. The allocator-level counterpoint: even with glibc hugepage tunables available, malloc workloads rarely benefit — allocation size and lifetime distributions decide whether hugepage backing helps, and most malloc traffic is small and short-lived. Counterweights the upstream llama.cpp hugepage win: the benefit is real for large long-lived weight allocations precisely because inference weights are the unusual case — huge contiguous, long-lived, sequentially accessed. Benefit is allocation-shape-determined, yet again.
