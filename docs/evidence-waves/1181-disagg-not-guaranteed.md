# Wave: entry 1181 (2026-12-24)

## 1181. disaggregation benefits not guaranteed: depend on request load and kv transfer medium; colocated 2-gpu setup beats every disaggregated ttft — ACM re-evaluation — https://dl.acm.org/doi/10.1145/3805621.3807662
- Grade: A (peer-reviewed, DVFS-instrumented performance-energy Pareto frontiers)
- Bucket: disaggregation. Independent re-evaluation with energy measurement: disaggregated setups ordered by TTFT exactly follow the KV transfer medium depth (GPU-direct < CPU offload < disk), and surprisingly a colocated two-GPU baseline achieves the best TTFT at all batch sizes. The naive performance assumption — disaggregation always helps — is measured false; energy-performance Pareto frontiers must be evaluated per deployment.
