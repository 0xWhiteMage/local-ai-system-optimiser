# Wave: entry 9968 (2026-12-26)

## 9968. Feedback-alignment evaluation audit on deep residual networks: the standard accuracy-plus-cosine-similarity evaluation pair misses two silent failure modes — measurement degeneracy, where residual-scale growth drives the reference gradient below the cosine denominator clamp so the CLAMP SETS THE REPORTED VALUE, and aggregation collapse, where global mean cosine hides alignment concentrated at one network end. On the audited CIFAR residual networks the standard pair flags success where per-layer analysis shows failure. Aggregate similarity metrics can be artifacts of numerical guardrails: the reported number reflects the clamp configuration, not the measured phenomenon, and no accuracy signal reveals it. Method evaluation requires scale-stability, reference-validity, and depth-utility checks with per-layer resolution — a protocol applicable well beyond feedback alignment, since denominator clamps and global averaging are near-universal in training-dynamics measurement. https://arxiv.org/abs/2606.21126

- Grade: A
- Bucket: measurement-validity
