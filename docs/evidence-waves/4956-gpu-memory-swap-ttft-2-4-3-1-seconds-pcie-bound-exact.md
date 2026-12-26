# Wave: entry 4956 (2026-12-26)

## 4956. gpu memory model swapping adds 2.4-3.1 seconds ttft limited by pcie bandwidth making multi-model cpu-resident serving viable but slow to first token — vendor measurement — https://developer.nvidia.com/blog/cut-model-deployment-costs-while-keeping-performance-with-gpu-memory-swap/

- Grade: B+ (vendor measurement, NVIDIA)
- Bucket: serving-evidence. The model swap cost exact: pcie-bound model swapping costs seconds per switch making multi-model density trade latency for capacity — 2.4-3s. capacity lever real.
