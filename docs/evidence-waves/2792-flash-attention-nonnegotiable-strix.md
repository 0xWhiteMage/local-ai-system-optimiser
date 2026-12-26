# Wave: entry 2792 (2026-12-26)

## 2792. strix halo optimization measurement: flash attention is the non-negotiable first step, real-world bandwidth 215 gb/s on lpddr5x-8000 — backend selection secondary — operator measurement — https://www.hardware-corner.net/strix-halo-llm-optimization/

- Grade: C+ (operator measurement)
- Bucket: amd-platform. Attention implementation dominates backend selection on strix halo: flash attention is the difference between usable and not, before any vulkan-versus-rocm question. Kernel-level optimizations outrank driver-level ones — the measurement hierarchy: algorithmic first, backend second, os tuning last.
