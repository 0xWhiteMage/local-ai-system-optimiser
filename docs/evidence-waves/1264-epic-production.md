# Wave: entry 1264 (2026-12-24)

## 1264. expert parallelism production deployment at 10k-gpu scale: communication time reduced up to 40 percent and per-token latency 21 — EPIC — https://doi.org/10.1145/3789240.3829201
- Grade: A (peer-reviewed, production deployment at scale across multiple model families)
- Bucket: expert-parallelism. Production expert-parallelism at O(10K) GPUs: expert workload imbalance creates stragglers and inter-GPU transfers dominate even after balancing — experience-driven migration plus topology-adaptive transport cuts communication time up to 40% and per-token latency 21%. Compute-only load balancing leaves NIC hotspots that become the bottleneck under load: placement must be communication-aware, not just compute-aware.
