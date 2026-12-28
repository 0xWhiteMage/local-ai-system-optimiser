# Wave: entry 10102 (2026-12-26)

## 10102. Training-free caching measurement for inversion-based image editing: applying caching policies independently to inversion and denoising stages leaves a shared-budget planning problem unresolved — where to refresh within each stage and how to allocate computation BETWEEN stages are joint decisions. Temporal-variation-exposure planning with exposure-balanced placement achieves end-to-end speedups of 2.80x and 2.67x with LPIPS 0.107-0.137 relative to full-inference outputs, transferring across architectures. Per-component optimization of a shared-resource system is structurally incomplete: locally-optimal cache schedules ignore that compute spent in one stage is unavailable in the other. The same joint-budget structure appears throughout inference systems — prefill versus decode, drafting versus verification, retrieval versus generation — and the per-stage-tuning default in the literature systematically leaves cross-stage allocation gains unclaimed. Speedup claims measured with independently-tuned stages understate what joint planning achieves. https://arxiv.org/abs/2612.31063

- Grade: A-
- Bucket: memory-hierarchy
