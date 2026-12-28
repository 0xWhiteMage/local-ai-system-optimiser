# Wave: entry 9847 (2026-12-26)

## 9847. ContiguousKV systems analysis of prefix KV-cache offloading: semantic-aware KV pruning algorithms select important tokens in fine granularity while storage systems manage I/O in coarse fixed-size blocks — the granularity mismatch causes severe read amplification, and the sequential dependency between identifying important tokens and loading the cache creates idle I/O and compute bubbles. Algorithm-level compression wins are eaten by systems-level layout mismatches: the pruning algorithm and the storage layer are designed against different cost models, so the measured end-to-end benefit is a fraction of the algorithmic benefit. Cross-layer contracts — layout following pruning decisions — are required before algorithmic sparsity translates to I/O savings. Measuring compression ratios without measuring read amplification overstates the deployable benefit by the granularity gap. https://arxiv.org/abs/2601.13631

- Grade: A-
- Bucket: memory-hierarchy
