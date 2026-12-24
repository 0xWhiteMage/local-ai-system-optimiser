# Wave: entry 1373 (2026-12-24)

## 1373. memory-reclaim granularity dominates ballooning speed: 4kib virtio-balloon reclaims 0.95 gib per second versus 143x faster at 2mib — hyperalloc measurement — https://doi.org/10.1145/3689031.3717484
- Grade: A (peer-reviewed systematic comparison)
- Bucket: memory-management. Reclaim granularity is everything: virtio-balloon's 4KiB page-by-page reclaim achieves only 0.95 GiB/s while 2MiB granularity is 143x faster — per-page syscall and mapping overheads dominate completely. Memory-management mechanism costs scale with operation count not bytes: coarse granularity is a 100x performance variable for the same logical operation.
