# Wave: entry 3881 (2026-12-26)

## 3881. a light prefill suffers over 10x latency slowdown when batched with heavy prefills while heavy prefills degrade 3x from light ones: batch mixing interference is asymmetric and severe — measurement — https://acm-stag.literatumonline.com/doi/full/10.1145/3732941

- Grade: B+ (controlled measurement)
- Bucket: serving. The prefill-mixing interference quantified: once total batch tokens exceed the accelerator saturation threshold latency increases dramatically — small requests pay disproportionately for sharing with large ones. Continuous batching fairness is not uniform. Scheduling must consider request size composition not just count.
