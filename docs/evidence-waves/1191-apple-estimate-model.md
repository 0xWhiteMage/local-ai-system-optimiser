# Wave: entry 1191 (2026-12-24)

## 1191. apple silicon decode estimation model: bandwidth times 0.783 efficiency plus 1.46ms fixed per-token cost; below 4gb weights fixed cost dominates — llmcheck methodology — https://llmcheck.net/methodology
- Grade: B+ (689-point open dataset with provenance labels, model fitted to vendor-published figures)
- Bucket: estimation-model. The Apple Silicon decode model: tok/s = 1 / (model_bytes / (bandwidth x 0.783) + 1.46 ms) — the 0.783 bandwidth-efficiency constant and the 1.46ms fixed per-token kernel-launch/sampling cost are solved from vendor-published measurements. Below roughly 4GB of weights the fixed cost takes over and doubling bandwidth stops doubling speed — small models are launch-bound, not bandwidth-bound.
