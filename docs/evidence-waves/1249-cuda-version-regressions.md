# Wave: entry 1249 (2026-12-24)

## 1249. cuda version regressions confirmed across independent reports: 12.1-to-12.4 cost 25-30 percent on 30-series flash attention; driver above 576.33 cost 70-to-50 t/s — multiple corroborating reports — https://mechanisticinterpretability.com/forum/thread?id=470
- Grade: B (multiple independent reproductions with rollback confirmation)
- Bucket: driver-versions. Independent corroboration of stack-version sensitivity: CUDA 12.4 cost 25-30% on Ampere flash-attention paths (rollback restored performance), driver versions above 576.33 cost 20+ tok/s on laptop Blackwell. The pattern generalizes: inference software stacks regress across versions in model-and-architecture-specific ways that only measurement catches.
