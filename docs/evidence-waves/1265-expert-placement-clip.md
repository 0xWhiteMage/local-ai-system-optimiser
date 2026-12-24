# Wave: entry 1265 (2026-12-24)

## 1265. data-based expert placement reduces all-to-all volume 6 percent median but kernel inefficiency halves the realized gain — activation-pattern scaling study — https://arxiv.org/abs/2604.23150
- Grade: A- (controlled multi-model evaluation, 100-500 global batches)
- Bucket: expert-parallelism. Expert placement by activation patterns: all-to-all message size reduced up to 20% — but communication time only 9-12% because the underlying all-to-all kernel is inefficient, translating to 5.5-6% layer runtime. Placement optimization gains are clipped by kernel quality: the communication primitive, not the placement algorithm, becomes the binding constraint.
