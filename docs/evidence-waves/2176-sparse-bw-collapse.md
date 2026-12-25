# Wave: entry 2176 (2026-12-25)

## 2176. sparse attention destroys bandwidth utilization: hbm utilization falls 36 to 7.3 percent because gather patterns defeat streaming — sm utilization halves too — ncu measurement — https://arxiv.org/html/2603.13430v1
- Grade: A- (ncu-instrumented measurement)
- Bucket: gpu-inference. The sparse-attention trap quantified: skipping computation sounds free but the irregular memory access pattern wastes the bandwidth it was supposed to save — you pay the memory cost without the streaming efficiency. Decode's bandwidth-bound nature means access pattern regularity matters as much as volume. Sparsity techniques can lose on the exact metric they target.
