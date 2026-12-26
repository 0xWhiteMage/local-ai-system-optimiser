# Wave: entry 3022 (2026-12-26)

## 3022. zswap shrinker tripled pass times for cyclic workloads by writing back pages that were not cold: helps only truly idle memory, hurts everything that cycles — measured comparison — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The shrinker boundary mapped: writeback of compressed pages is correct exactly when memory is genuinely cold and wrong exactly when it cycles — inference kv and workspace memory cycles, making shrinker-on harmful for inference hosts. Validates keeping zswap read-only: the correct shrinker decision requires knowing workload coldness distributions no system-level default can encode.
