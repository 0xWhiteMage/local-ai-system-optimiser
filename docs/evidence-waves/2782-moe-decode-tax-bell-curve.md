# Wave: entry 2782 (2026-12-26)

## 2782. the moe serving tax is bell-shaped in batch size: minimal at batch one 1.05x, peaks at medium batch 2-3x, declines at large batch — decode tax more persistent than prefill — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving-moe. The moe tax is not a constant: single-user decode nearly escapes it while medium-batch serving pays worst — the worst case is exactly the operating point most self-hosters target. Higher sparsity means higher tax. Dense-equivalence comparisons that quote one batch size are measuring one point on a curve that triples.
