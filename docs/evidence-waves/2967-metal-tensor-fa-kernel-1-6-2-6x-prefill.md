# Wave: entry 2967 (2026-12-26)

## 2967. metal tensor-api flash attention kernel: 1.6-2.6x on prefill shapes above a measured crossover with bit-exact accuracy — upstream measurement on m5 — https://github.com/ggml-org/llama.cpp/pull/29570

- Grade: A- (upstream measurement)
- Bucket: apple-silicon. The kernel-generation progression continues: hardware tensor apis unlock large prefill gains but only above a size crossover — small batches keep the old kernel because the new one is slower there. Even upstream kernel improvements are conditional improvements with measured crossover points, never universal wins. Replicates the no-free-lunch pattern inside single kernels.
