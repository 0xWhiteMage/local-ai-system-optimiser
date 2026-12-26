# Wave: entry 2727 (2026-12-26)

## 2727. mglru frequency guided promotion patch series: positive readings across five platforms desktop server android x86 arm64 — upstream development — https://lkml.rescloud.iu.edu/2610.1/19281.html

- Grade: B+ (upstream patch series with cross-platform measurements)
- Bucket: linux-memory. The reclaim mechanism is still being redesigned upstream: frequency-guided promotion changes which pages survive, positive across five platforms — evidence that current-generation behavior (including the swappiness bypass) is transitional, not settled. Any tuning calibrated to today's mglru semantics is calibration to a moving target — the strongest argument for detection over mutation in the memory-reclaim space.
