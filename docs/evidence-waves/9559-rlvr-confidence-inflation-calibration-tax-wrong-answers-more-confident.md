# Wave: entry 9559 (2026-12-26)

## 9559. Paired item-by-item checkpoint comparison: RL-with-verifiable-rewards post-training systematically raises confidence on items the model still answers incorrectly, usually without changing the predicted answer — a calibration tax replicated across three benchmarks and three model scales, driven by item-dependent rescaling of option logits rather than difficulty; the tax distribution tracks the training recipe not item difficulty. Reinforcement post-training decouples stated confidence from correctness, so confidence thresholds tuned on the base model miscalibrate after RL even where accuracy improved. https://arxiv.org/abs/2612.40101

- Grade: A
- Bucket: correctness-validation
