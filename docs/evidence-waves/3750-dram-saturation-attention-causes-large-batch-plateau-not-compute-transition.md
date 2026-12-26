# Wave: entry 3750 (2026-12-26)

## 3750. the large-batch throughput plateau is caused by dram saturation in attention not transition to compute-bound: attention arithmetic intensity stays constant so memory bandwidth ceilings cap serving — measurement — https://arxiv.org/abs/2503.08311

- Grade: A- (systematic measurement)
- Bucket: inference-physics. The plateau mechanism documented: batching increases gemm arithmetic intensity but attention intensity remains flat because kv reads scale with compute — the throughput ceiling is memory-attention-bound even at large batch. Compute resources sit underutilized while memory saturates. Capacity cannot be fixed by compute.
