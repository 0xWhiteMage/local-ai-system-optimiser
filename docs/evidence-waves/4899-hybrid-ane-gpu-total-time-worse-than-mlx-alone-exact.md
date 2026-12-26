# Wave: entry 4899 (2026-12-26)

## 4899. hybrid ane-prefill gpu-decode total time is worse than mlx alone at every prompt length despite prefill parallelism making phase-disaggregation on unified memory counterproductive — measurement — https://atomgradient.github.io/hybird-batch-prefill-on-ane/paper.pdf

- Grade: B (systematic measurement)
- Bucket: apple-silicon. The unified-memory disaggregation negative: splitting phases across units loses to single-unit execution because transfer and synchronization dominate — negative measured. engine design constraint.
