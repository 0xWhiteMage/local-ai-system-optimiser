# Wave: entry 1445 (2026-12-24)

## 1445. batch-invariant kernels make bit-exact reproduction possible: fixed batch geometry reaches 100 percent agreement across 60,120 pairwise comparisons — blocklock measurement — https://arxiv.org/abs/2611.06977
- Grade: A- (systematic cross-hardware validation)
- Bucket: determinism. The fix exists and is quantified: batch-invariant kernel geometry achieves 100% token-sequence and top-20 logit agreement across batch sizes and companion combinations — proving the nondeterminism is kernel-shape-dependent, not fundamental. Reproducibility is a kernel-design choice: serving systems can have exactness if they're willing to constrain batch geometry.
