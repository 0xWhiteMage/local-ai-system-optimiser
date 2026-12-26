# Wave: entry 3234 (2026-12-26)

## 3234. on strix halo a 104 gib model generates 6.43x faster through vulkan than rocm with matched settings: backend dominance is model-size and placement-dependent — measurement — https://www.soothill.io/blog/2026/08/27/qwen38-flash-next-rocm-vulkan-strix-halo/

- Grade: C+ (controlled single-system measurement)
- Bucket: amd-platform. The backend-choice workload dependence deepens: rocm wins small-model prefill but loses catastrophically on very large models — the operative variable is memory placement paths under gtt pressure. Even within one machine and one engine there is no stable backend answer. Backend comparison must be per-model-size, validating the advisory-only posture.
