# Wave: entry 2047 (2026-12-25)

## 2047. weight placement insufficient for multi-node cpu decode: synchronization cost dominates once placement is fixed — ternary llm measurement — https://arxiv.org/abs/2610.28620
- Grade: A- (controlled measurement)
- Bucket: cpu-inference. The numa story's second act: fixing first-touch placement is necessary but not sufficient — per-token synchronization across nodes becomes the binding constraint. Explains the xeon measurement showing latency-sync-bound decode at a third of bandwidth: barriers per token multiply with node count. Multi-socket cpu inference has a synchronization ceiling independent of memory placement.
