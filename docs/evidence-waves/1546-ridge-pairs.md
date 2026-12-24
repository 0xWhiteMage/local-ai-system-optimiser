# Wave: entry 1546 (2026-12-24)

## 1546. operational intensity determines placement: the same operator is compute-bound on one backend and memory-bound on another making operator placement a per-backend decision — roofline regime analysis — https://arxiv.org/abs/2606.16332
- Grade: A- (systematic analysis)
- Bucket: roofline. Ridge-crossing asymmetry: an operator can be memory-bound on CPU but compute-bound on a weaker accelerator or vice versa — the backend-asymmetric regime. Placement decisions require per-backend roofline analysis, not universal operator classification. The 'memory-bound vs compute-bound' label belongs to operator-BACKEND pairs, not operators.
