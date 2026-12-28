# Wave: entry 9886 (2026-12-26)

## 9886. SANE survey-noise decomposition for satellite wealth prediction: each ground-truth cluster label averages the asset index of only about 20 surveyed households, so differencing two survey rounds compounds their sampling noise while the true change signal is far weaker — 30% of the level-to-change performance gap is attributable to label sampling noise, and while foundation models reach r2=0.74 for wealth LEVELS, cluster-level CHANGE prediction stays near zero across all models. The noise ceiling binds before the model ceiling: differencing noisy measurements destroys signal-to-noise ratio even when each measurement is individually decent, and downstream task difficulty is partly a measurement-arithmetic artifact. Program evaluation built on differenced small-sample labels cannot succeed regardless of model quality — the binding constraint is survey design, not machine learning. Reliability bounds from label-noise estimation should gate claims before model comparison begins. https://arxiv.org/abs/2612.40961

- Grade: A
- Bucket: measurement-validity
