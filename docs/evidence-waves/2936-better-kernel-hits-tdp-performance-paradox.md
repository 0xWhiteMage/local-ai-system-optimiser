# Wave: entry 2936 (2026-12-26)

## 2936. the more performant hand-written kernel consistently hits the tdp limit forcing frequency reduction that limits performance: gpu power budgets can be insufficient to utilize tensor cores fully — measurement — https://doi.org/10.1109/hipcw66559.2025.00061

- Grade: A- (peer-reviewed measurement)
- Bucket: power. The optimization paradox measured: making kernels faster makes them hit power limits sooner, converting software improvement into clock reduction — the better the code the more the hardware throttles it. Power-limited regimes invert the usual optimization logic: efficiency improvements buy clock headroom, not speed. Validates measuring power alongside performance because the two are coupled through the cap.
