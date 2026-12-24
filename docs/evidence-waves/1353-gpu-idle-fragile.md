# Wave: entry 1353 (2026-12-24)

## 1353. gpu idle states are software-fragile: multi-monitor setups pin maximum power state — driver-level idle regression documented — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/752
- Grade: B+ (vendor-tracked driver issue, widely reproduced)
- Bucket: idle-power. GPU idle power is configuration-fragile: documented driver behavior keeps the GPU at maximum power state when multiple monitors are connected — display configuration silently overrides idle-downclocking. Idle-power baselines are machine-configuration-dependent: the same GPU idles at wildly different power depending on display topology, a confounder for any power measurement.
