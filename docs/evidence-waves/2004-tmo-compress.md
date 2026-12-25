# Wave: entry 2004 (2026-12-25)

## 2004. quantized ml model memory compresses only 1.3-1.4x: tmo production data confirms compressed offloading ineffective for byte-encoded model data — ssd backend wins — meta fleet — https://dl.acm.org/doi/10.1145/3746651
- Grade: A (production fleet, multi-year)
- Bucket: memory-compression. Fleet-scale confirmation of the zram-on-kv-cache finding generalized: quantized model data is already high-entropy, so compression-based memory savings barely apply to exactly the data inference hosts care about. Meta's own answer for ml memory was ssd offload not compression. Validates the project's zram advisory evidence base at the largest possible scale.
