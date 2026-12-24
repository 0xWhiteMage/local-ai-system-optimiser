# Wave: entry 1093 (2026-12-24)

## 1093. schedutil held clocks low during decode on linux-MLX; performance governor kept them topped — omarchy-mlx benchmarks — https://github.com/joshuaswarren/omarchy-mlx/blob/main/docs/BENCHMARKS.md
- Grade: B+ (methodology-explicit repeated measurements, governor named per row)
- Bucket: governor-evidence. On Apple-silicon Linux (MLX decode), schedutil held clocks low during decode while the performance governor kept them at maximum — cross-platform corroboration of the GB10 governor evidence, and the benchmark itself now names governor per row because it is a first-order confounder.
