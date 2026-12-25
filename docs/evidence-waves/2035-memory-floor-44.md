# Wave: entry 2035 (2026-12-25)

## 2035. batch-1 decode memory floor falls as peak bandwidth grows across 44 gpu configurations: memory-bound but not bandwidth-limited — latency floor dominates — cross-gpu study — https://arxiv.org/html/2605.30571
- Grade: A (large controlled cross-hardware study)
- Bucket: gpu-clocks. The reconciliation study: batch-1 decode is memory-bound in type but not bandwidth-limited in practice — what scales with hardware is a latency floor, not bandwidth utilization. Explains every bandwidth-gain-no-decode-gain result in the ledger and predicts them: for batch-1 interactive use, memory latency and overhead dominate. Bandwidth marketing is irrelevant to single-user decode performance; the whole decode-optimization question is latency-shaped.
