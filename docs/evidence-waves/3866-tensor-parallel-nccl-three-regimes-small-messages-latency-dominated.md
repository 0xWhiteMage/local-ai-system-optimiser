# Wave: entry 3866 (2026-12-26)

## 3866. tensor parallel communication has three competing regimes: at small batch sizes the fixed latency term dominates regardless of bandwidth making interconnect speed irrelevant — measurement — https://arxiv.org/html/2610.05305

- Grade: B+ (controlled measurement)
- Bucket: serving. The parallelism communication decomposition: decode-shaped small messages are latency-bound not bandwidth-bound so faster interconnects cannot help — the bandwidth benefit materializes only at larger batch sizes. Tensor parallelism efficiency is batch-dependent. Communication optimization must target latency not bandwidth for decode.
