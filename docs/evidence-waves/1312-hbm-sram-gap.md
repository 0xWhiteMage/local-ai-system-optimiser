# Wave: entry 1312 (2026-12-24)

## 1312. hbm versus sram bandwidth disparity quantified: 1.5-2 tb/s versus ~19 tb/s per-sm on a100 — the memory hierarchy gap attention must respect — flashattention hardware analysis — https://arxiv.org/html/2205.14135v2
- Grade: A (peer-reviewed hardware characterization)
- Bucket: memory-hierarchy. The GPU memory hierarchy quantified: on-chip SRAM bandwidth (~19 TB/s aggregate) exceeds HBM (1.5-2 TB/s) by an order of magnitude while being orders smaller in capacity — the 10x bandwidth tier-gap is what makes IO-aware kernel design profitable. Kernel performance engineering is traffic-shaping across this hierarchy, not arithmetic optimization.
