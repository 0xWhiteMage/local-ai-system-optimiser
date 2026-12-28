# Wave: entry 9946 (2026-12-26)

## 9946. Passage-grounded question-answering analysis across three benchmarks and three model families: predictive confidence provides little indication of whether an answer is grounded in the supplied passage — confident unsupported answers are the norm, not the exception. Modeling attention propagation across a token-times-layer graph and measuring whether attention paths from answer predictions actually reach evidence spans separates grounded from ungrounded answers where surface probabilities cannot. Confidence is generated independently of evidence access: the same forward pass can produce high-confidence output whose attention never touched the supporting text. Single-pass grounding verification requires cross-layer evidence-access measurement, not output statistics — confidence calibration for grounded tasks is construct-invalid because the confidence does not measure the grounding pathway. https://arxiv.org/abs/2612.40479

- Grade: A-
- Bucket: correctness-validation
