# Wave: entry 9647 (2026-12-26)

## 9647. Measurement-model analysis across Qwen2.5 models 0.5B-72B: expected calibration error conflates three separate failures — whether confidence phrases carry correctness information at all (discrimination), whether the model is over/under-confident (level), and whether its phrases mean what readers mean (lexicon); a 0.5B model looking severely overconfident by ECE (0.76) actually has uninformative confidence (AUROC 0.52) — the phrases carry no signal, so no recalibration can fix it — while discrimination rises with scale. Calibration correction is impossible where discrimination is absent, and ECE scores cannot distinguish that case from correctable bias. https://arxiv.org/abs/2612.19880

- Grade: A
- Bucket: measurement-validity
