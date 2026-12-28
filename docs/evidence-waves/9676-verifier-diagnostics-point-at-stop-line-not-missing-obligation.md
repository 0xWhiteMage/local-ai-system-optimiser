# Wave: entry 9676 (2026-12-26)

## 9676. Adversarial harness evaluation scoring eBPF verifier diagnostic tools against the lines developers actually changed to fix rejected programs: the primary diagnostic location is on the fix in only 34 of 74 scorable cases against 7 expected for a random line, because the diagnostic names the line where the verifier stopped rather than the line where the missing safety obligation should have been established. Static-analysis diagnostics are termination locations, not fault locations — automated repair guided by diagnostic position targets the wrong line half the time. https://arxiv.org/abs/2612.30048

- Grade: A-
- Bucket: correctness-validation
