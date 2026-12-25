# Wave: entry 2191 (2026-12-25)

## 2191. sm utilization overstates useful decode compute 60x: hardware counts padded m64 mma tiles as work — batch-1 decode useful flop throughput is 0.11 percent of peak — metric-instrumented analysis — https://arxiv.org/abs/2609.12923
- Grade: A (metric-instrumented analysis)
- Bucket: methodology. The decode-utilization confusion finally mechanized: tensor-core granularity means a batch-1 gemv fills 1.56 percent of each padded tile — the counter can't distinguish padding from work. Even corrected utilization metrics mislead at low batch. And the fragment-fill is bandwidth-bound regardless of tile selection: no kernel can fix it. The batch-1 compute-idle finding is structural to tensor-core geometry, not optimization failure.
