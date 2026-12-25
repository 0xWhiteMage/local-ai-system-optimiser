# Wave: entry 1962 (2026-12-25)

## 1962. moe offload memory-performance tradeoff is linear and quantifiable: 2000mb less peak memory per additional offloaded expert layer, speed dropping correspondingly — caching-prefetching analysis — https://arxiv.org/pdf/2511.05814
- Grade: A- (controlled measurement)
- Bucket: model-runtime. The offload dial quantified: memory savings and speed cost scale linearly with offload count — operators can compute their exact operating point rather than guessing. Expert activation distributions are layer-dependent (middle layers more skewed) — layer-uniform offload policies are structurally suboptimal, echoing the layer-level-offload-coarse-wrong evidence.
