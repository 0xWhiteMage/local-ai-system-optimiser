# Wave: entry 3631 (2026-12-26)

## 3631. retrieval workloads show extreme access skew with 5 percent of chunks serving 60 percent of requests and cross-user reuse at 94 percent: cache effectiveness depends on exploiting the skew not the average — measurement — https://arxiv.org/abs/2502.15734

- Grade: B+ (production measurement)
- Bucket: kv-cache. The rag reuse distribution quantified: chunk popularity is zipfian so small caches capture most benefit — cache sizing should target the skew not the corpus. Cross-user reuse dominates within-session making shared caches far more valuable than per-user allocation. Validates workload-aware cache tiering.
