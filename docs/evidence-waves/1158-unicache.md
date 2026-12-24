# Wave: entry 1158 (2026-12-24)

## 1158. unicache: heterogeneous workloads need reuse-pattern-aware eviction — hit rates +17 percent, latency down 3.63x — ACM — https://dl.acm.org/doi/pdf/10.1145/3805652
- Grade: A (peer-reviewed, vLLM implementation, trace-driven characterization)
- Bucket: kv-eviction. Production workloads mix session reuse (multi-turn chat) with structural reuse (single-turn API) in proportions that change the optimal eviction policy; UniCache's joint capture improves hit rates up to 17.32% and reduces latency up to 3.63x under heterogeneous load — corroborates that single-policy serving leaves measurable performance unclaimed.
