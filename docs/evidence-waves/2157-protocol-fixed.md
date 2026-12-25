# Wave: entry 2157 (2026-12-25)

## 2157. small-batch pcie transfer bottleneck is fixed protocol cost not bandwidth: 33 percent protocol header overhead at batch 32 falling to 1 percent at batch 1024 — utilization rises 38 to 62 percent — staged analysis — https://dl.acm.org/doi/pdf/10.1145/3821578
- Grade: A- (staged latency analysis)
- Bucket: gpu-inference. The transfer-cost decomposition across batch sizes: small batches are dominated by fixed per-message costs, large by payload movement — different bottlenecks need different fixes. Batching amortizes protocol overhead but never eliminates transfer dominance. Explains why offload penalty is worst exactly in the interactive low-batch regime where users most often run it.
