# Wave: entry 9445 (2026-12-26)

## 9445. Determinism economics: most GPU kernels use shape-consistent reductions, so a sequence in a consistent state usually stays consistent even under dynamic batching — full batch-invariant kernels impose fixed overhead regardless of how much workload needs determinism, while a fast-path-plus-verify-rollback design enforces determinism only where the fast path diverges; determinism is cheaper as a scheduling property than a kernel property. https://arxiv.org/abs/2601.17768

- Grade: A-
- Bucket: correctness
