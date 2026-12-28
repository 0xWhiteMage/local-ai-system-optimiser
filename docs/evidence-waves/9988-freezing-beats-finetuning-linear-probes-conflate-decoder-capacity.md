# Wave: entry 9988 (2026-12-26)

## 9988. Controlled evaluation of eight vision-foundation-model backbones across six surgical benchmarks under both frozen and finetuned regimes: for the four strongest backbones, freezing BEATS the finetuning recipe by 3.4 to 13.4 mIoU — exactly the opposite of standard adaptation practice. Standard linear-probe evaluations MISS this because they conflate decoder capacity with backbone adaptation: how good frozen features already are predicts how aggressively the backbone should be adapted, and the strongest features are the ones most damaged by finetuning. In-domain pretraining helps largely in the frozen regime, where it is worth roughly 4x the downstream labels. Adaptation intensity is not monotonic in benefit — the default finetune-everything practice destroys exactly the features that make strong backbones strong. Practitioners validating adaptation choices by finetuned-benchmark comparisons measure decoder compensation, not backbone quality. https://arxiv.org/abs/2612.40294

- Grade: A
- Bucket: measurement-validity
