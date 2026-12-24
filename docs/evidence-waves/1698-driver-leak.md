# Wave: entry 1698 (2026-12-24)

## 1698. driver 590.48.01 regression: 80gb unified memory not released after cuda process exit on gb10 — invisible to all meminfo accounting categories, only drop_caches or module unload reclaims — nvidia forum, vendor-confirmed unsupported — https://forums.developer.nvidia.com/t/driver-590-48-01-regression-uma-memory-not-released-after-cuda-process-exit-works-on-580-126-09/359969
- Grade: B+ (reproduced operator report + vendor response)
- Bucket: gpu-memory. The CUDA-memory-invisibility finding has a regression dimension: leaked unified memory appears in NO standard accounting category — not AnonPages, Cached, Slab, or PageTables — yet MemAvailable drops. Memory leak detection by category inspection is structurally blind on GB10; only MemAvailable movement is truthful. Driver upgrades carry memory-lifecycle regression risk independent of performance.
