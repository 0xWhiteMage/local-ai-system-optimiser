# Wave: entry 5684 (2026-12-26)

## 5684. speculative decoding fails on apple silicon because mlx already achieves 85 percent memory bandwidth utilization leaving no headroom for free verification compute — batched queries linearly increase kv bandwidth demand so verification is not free exactly where speculation needs it — controlled measurement — https://atomgradient.github.io/mlx-inference-bench/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: speculation-evidence. The speculation bandwidth mechanism: verification batching is free only when bandwidth headroom exists so speculation cannot help bandwidth saturated accelerators — measured.
