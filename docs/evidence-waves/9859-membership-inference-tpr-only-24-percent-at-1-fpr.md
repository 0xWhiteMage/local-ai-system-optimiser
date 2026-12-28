# Wave: entry 9859 (2026-12-26)

## 9859. SERSEM++ white-box membership inference evaluation on 2,500 labeled files: even with layer-wise and block-level probe ensembling, true-positive rates at a 1% false-positive budget are only 24.2% on StarCoder2-3B and 25.5% on Mellum-4B despite ROC-AUCs of 0.89 — three-quarters of genuinely contaminated files pass undetected at operationally-acceptable false-positive rates, and membership evidence concentrated in a single code block is weakened by file-level averaging. Contamination auditing is structurally weak evidence: a clean membership-inference result does not mean clean training data, it means nothing detectable was localized strongly enough. Negative contamination results carry almost no information at deployment-realistic error budgets — decontamination claims and benchmark-integrity assurances built on membership inference are assurance theatre at these detection rates. Contamination control requires construction-time exclusion, not post-hoc detection. https://arxiv.org/abs/2612.32520

- Grade: A-
- Bucket: correctness-validation
