# Wave: entry 4048 (2026-12-26)

## 4048. light prefill requests suffer 10x latency degradation when batched with heavy prefill: prefill interference is severity-asymmetric and saturates accelerators by token count — measurement — https://acm-stag.literatumonline.com/doi/full/10.1145/3732941

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The prefill interference asymmetry quantified: batch mixing exports cost disproportionately onto short requests making latency victimhood a batch-composition lottery — request latency depends on what shares the batch. Prefill batching is interference redistribution. Latency is roommate-dependent.
