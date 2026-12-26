# Wave: entry 2692 (2026-12-26)

## 2692. mlx set_wired_limit vendor documentation: the wired limit should remain strictly less than the total memory size — macos 15 plus only — official documentation — https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.set_wired_limit.html

- Grade: A- (vendor documentation)
- Bucket: apple-memory. Apple's own MLX documentation states the safety invariant verbatim: the wired limit must remain strictly less than total memory. Yet mlx_lm.server wires max_recommended_working_set_size by default — which the panic evidence shows is not sufficiently strict in practice. The vendor-documented invariant plus the panic evidence together make the macgpu headroom design vendor-aligned: the project enforces what the documentation advises and the default engine configuration violates.
