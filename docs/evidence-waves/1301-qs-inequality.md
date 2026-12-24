# Wave: entry 1301 (2026-12-24)

## 1301. the qs inequality: moe inference is bandwidth-disadvantaged versus quality-matched dense when qs less than 1 — the double penalty formalized — https://arxiv.org/abs/2603.08960
- Grade: A- (formal analysis validated against measured models)
- Bucket: moe-serving. The MoE bandwidth advantage is conditional, not automatic: expert weights amortize over only Bs tokens per batch (s = activation sparsity) while dense weights amortize over all B — so MoE moves MORE bytes per token than a quality-matched dense model whenever qs < 1. The naive 'MoE reads fewer bytes' claim ignores batching economics: quality-matched comparison inverts the assumed advantage at low batch sizes.
