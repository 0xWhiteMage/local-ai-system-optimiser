# Wave: entry 9673 (2026-12-26)

## 9673. Systems analysis motivating a model-first OS: on dedicated GPU hosts, general-purpose OS abstractions split model semantics in user-space frameworks from hardware control in kernels and proprietary GPU runtimes, and this boundary is why loading, parking, and switching multi-gigabyte models takes tens of seconds and stalls multi-model sharing beyond single-GPU capacity. Model-serving latency costs are partly structural OS overhead, not hardware or model intrinsic — the split-brain boundary between framework and kernel prevents the optimization both sides could jointly perform. https://arxiv.org/abs/2612.35986

- Grade: B+
- Bucket: memory-hierarchy
