# Wave: entry 1632 (2026-12-24)

## 1632. packet processing cores dominate server energy more than application cores: co-allocating both cuts consumption 17-20 percent while cutting application cores alone saves under 1.3 percent — ecocore measurement — https://dl.acm.org/doi/full/10.1145/3725843.3756021
- Grade: A (peer-reviewed MICRO)
- Bucket: cpu-power. Energy attribution in network-facing services is counterintuitive: packet processing cores influence energy as strongly as application cores, and reducing application cores alone saves almost nothing. Power management that ignores the network-processing half of the workload optimizes the smaller term. For inference serving, the network path is a first-class energy component — not just the GPU.
