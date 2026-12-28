# Wave: entry 9693 (2026-12-26)

## 9693. Documented iteration across three versions of an activation-sparse model line: V1 trained at high sparsity but ran SLOWER on dense GPUs, and V2 lowered fixed-checkpoint energy while trailing a same-budget dense control by about 18% in perplexity — activation sparsity speeds up decoding only when zeros are omitted from BOTH arithmetic and memory traffic while preserving model quality, and achieving one condition while missing another yields negative or quality-degraded results. Sparsity is a three-way joint constraint: unstructured-zero fraction alone predicts neither speed nor quality, and dense-hardware speedup claims require whole-path omission, not just zero counts. https://arxiv.org/abs/2612.38845

- Grade: B+
- Bucket: speculation
