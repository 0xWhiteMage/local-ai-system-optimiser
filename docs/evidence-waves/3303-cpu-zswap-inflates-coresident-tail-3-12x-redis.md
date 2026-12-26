# Wave: entry 3303 (2026-12-26)

## 3303. cpu-based zswap increases tail latency of co-running redis 3.2-12.1x: compression cpu cost taxes latency-sensitive neighbors while qat-offloaded zswap does not — measurement — https://doi.org/10.1109/lca.2025.3534831

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The zswap externality measured: compression is not free memory — it is cpu work that lands on the same cores as latency-critical work. The memory saving is real but the cost is paid by whatever shares the cpu. Validates zswap read-only posture: enabling compression is a workload-placement decision disguised as a memory decision.
