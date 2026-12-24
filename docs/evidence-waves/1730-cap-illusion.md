# Wave: entry 1730 (2026-12-24)

## 1730. the illusion of power capping in decode: h200 decode draws less than half of the 700w rating because kernels wait on hbm and the gpu idles between launches — throughput within a few percent under every cap, across four attention architectures — phase-aware characterisation — https://arxiv.org/html/2605.11999v2
- Grade: A (systematic peer-quality measurement)
- Bucket: gpu-power. The power-cap inertness finding now established rigorously across attention paradigms: decode is memory-wait-bound so the cap never binds, making it a non-lever for the phase that dominates serving cost. The cap appears to work (reported draw below cap) while doing nothing — measurement-by-dashboard is actively misleading. Energy-per-token optimisation must target clocks or scheduling, not caps.
