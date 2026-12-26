# Wave: entry 3483 (2026-12-26)

## 3483. for batch-1 decode on h100 default sdpa attention outperforms every explicitly selected backend: flash-attention 0.81x flashinfer 0.75x fa3 0.45x math 0.20x — measurement — https://arxiv.org/html/2605.30571

- Grade: B+ (controlled measurement)
- Bucket: engines. The attention-backend inversion quantified at decode: kernels optimized for large-batch prefill lose to the default heuristic at batch-1 — flashattention is a prefill-class optimization that backfires in the decode regime. Backend selection is phase-dependent even for the attention kernel itself. Explicit pinning beats automatic selection only when matched to regime.
