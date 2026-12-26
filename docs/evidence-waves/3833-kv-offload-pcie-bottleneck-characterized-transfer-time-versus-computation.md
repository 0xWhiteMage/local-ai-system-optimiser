# Wave: entry 3833 (2026-12-26)

## 3833. kv cache offloading bottlenecks decomposed: pcie transfer time competes directly with gpu computation and the break-even depends on cache-to-prefill token ratios — measurement — https://arxiv.org/abs/2601.19910

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The offload arithmetic documented: pcie 5 x16 peak 128gb/s is the ceiling for cache movement while gpu compute scales independently — offloading pays only when recomputation cost exceeds transfer cost and the ratio is workload-shaped. Zero-copy designs on nvlink-c2c change the constant not the shape. Memory hierarchy extension is ratio-dependent.
