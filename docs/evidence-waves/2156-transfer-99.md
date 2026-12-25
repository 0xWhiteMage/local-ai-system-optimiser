# Wave: entry 2156 (2026-12-25)

## 2156. transfer dominates offloaded inference at 86-99 percent of execution time across both phases: gpu compute is nearly negligible — layer-wise scheduling measurement — https://arxiv.org/abs/2611.01393
- Grade: A- (measured breakdown)
- Bucket: gpu-inference. The offload cost structure quantified completely: when weights don't fit, you are running a data-transfer workload with occasional compute. Decode is 99 percent transfer. Even perfect overlap can only hide compute — the transfer time is the floor. Quantifies why partial offload beats full offload and why bandwidth utilization matters more than anything else in this regime.
