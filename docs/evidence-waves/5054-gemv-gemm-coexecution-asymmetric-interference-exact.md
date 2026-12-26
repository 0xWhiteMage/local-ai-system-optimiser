# Wave: entry 5054 (2026-12-26)

## 5054. co-executing memory-bound gemv degrades both latency and bandwidth while compute-bound gemm is largely unaffected making interference asymmetric by phase — measurement — https://arxiv.org/pdf/2506.24045v2

- Grade: A- (controlled measurement, VTune)
- Bucket: serving-evidence. The phase interference asymmetry: memory-bound phases suffer interference while compute-bound phases inflict it making mixed serving systematically biased against decode — measured.
