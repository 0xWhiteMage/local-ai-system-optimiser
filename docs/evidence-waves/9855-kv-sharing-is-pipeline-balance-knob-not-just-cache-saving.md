# Wave: entry 9855 (2026-12-26)

## 9855. KV-Pipe stage-aware analysis of pipeline-parallel training: cross-layer KV sharing — studied almost exclusively as an inference cache-cost mechanism — reshapes pipeline workloads and can be used as a pipeline-balancing control knob, converting selected attention layers in tail-first order to drive the FLOPs imbalance ratio toward 1 with negligible runtime overhead and no online tuning. Techniques developed for one purpose carry latent leverage for structurally different problems: the memory-saving mechanism changes the compute profile, and the compute profile is the scarce variable in pipeline balance. Stage imbalance and pipeline bubbles are usually attacked with scheduling or partitioning — the workload itself can be reshaped instead. Cross-domain technique transfer requires measuring what the technique changes beyond its target metric. https://arxiv.org/abs/2608.15943

- Grade: A-
- Bucket: memory-hierarchy
