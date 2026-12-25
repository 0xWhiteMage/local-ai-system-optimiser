# Wave: entry 2015 (2026-12-25)

## 2015. tensor parallelism stops helping past 16 gpus and hybrid parallelism optimum is workload-dependent: hp wins compute-bound prefill, tp wins memory-bound decode — cross-engine measurement — https://dl.acm.org/doi/pdf/10.1145/3786335.3813165
- Grade: A (peer-reviewed cross-engine cross-model measurement)
- Bucket: parallelism. The parallelism-scaling ceiling measured across engines and models: latency flattens or worsens past 16 gpus, and which parallelism scheme wins depends on the prefill/decode mix. Strong scaling does not exist for inference. For multi-node gb10 clusters: node count is not a performance dial beyond the memory-fit requirement — consistent with the tp-pays-first-token-penalty evidence.
