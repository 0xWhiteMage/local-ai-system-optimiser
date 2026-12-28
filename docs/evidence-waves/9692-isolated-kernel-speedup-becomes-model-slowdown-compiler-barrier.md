# Wave: entry 9692 (2026-12-26)

## 9692. Measurement under whole-graph XLA compilation on Cloud TPUs: a custom Pallas RMSNorm kernel running 1.14x faster in isolation SLOWS DOWN compiled prefill, because registering a custom kernel inserts an opaque compiler barrier that severs matrix-unit epilogue fusions and introduces tile-layout mismatches against surrounding compiled code. Isolated microbenchmark speedups do not compose inside full models — the composition cost at the boundary can exceed the kernel saving, so kernel-level optimization validated only in isolation can be net-negative end-to-end. Direct evidence for measuring optimizations in situ rather than in microbenchmarks. https://arxiv.org/abs/2612.38023

- Grade: A
- Bucket: measurement-validity
