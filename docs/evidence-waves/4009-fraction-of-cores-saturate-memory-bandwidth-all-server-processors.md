# Wave: entry 4009 (2026-12-26)

## 4009. only a fraction of cores suffices to saturate memory bandwidth across all server processor families: memory-bound workloads cannot use additional cores making parallelism beyond saturation pure waste — measurement — https://dl.acm.org/doi/pdf/10.1145/3731599.3767707

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The bandwidth-saturation core fraction replicated cross-platform: memory-bound work like decode reaches its ceiling with few cores making thread count beyond the saturation point useless — provisioning memory-bound inference is bandwidth selection not core selection. Core count is not the binding constraint. Bandwidth saturation is universal.
