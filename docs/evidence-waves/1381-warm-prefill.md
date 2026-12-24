# Wave: entry 1381 (2026-12-24)

## 1381. gpu utilization is phase-and-warmth-dependent: cold prefill saturates 73-97 percent sm but decode runs 6.5-12.7 and warm prefill turns decode-like — hopper dissection — https://arxiv.org/abs/2609.12923
- Grade: A- (kernel-level SM utilization measurement across models and shapes)
- Bucket: utilization. GPU utilization anatomy: cold prefill dense GEMMs saturate at 92% mean SM utilization, decode idles at 9.4%, and — the subtle finding — warm prefill with cache reuse collapses to decode-like utilization (8-11% at small shapes) because cached prefixes shrink the GEMM row dimension. 'GPU underutilized' is regime-specific: cache-hit-heavy serving is a low-utilization regime even during prefill.
