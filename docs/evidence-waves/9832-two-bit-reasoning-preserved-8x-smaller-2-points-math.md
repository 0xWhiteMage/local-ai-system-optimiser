# Wave: entry 9832 (2026-12-26)

## 9832. ThinkBit two-bit scalar quantization measurement: a 14B model quantized to 3.74GB scores 95.5 on MATH-500 against 97.5 for the 29.5GB bfloat16 original — near-8x compression at a cost of 2 points of reasoning accuracy — while at 1.7B matched size, recalibrated checkpoints score 46.6 against 30.0 for prior EfficientQAT, and 79.5 after quantization-aware training on reasoning traces. The paper opens by noting two-bit methods are usually judged by perplexity and multiple-choice accuracy, both of which say little about whether the model can still reason — the evaluation-validity gap in compression measurement. Layerwise schemes do not capture how quantized layers interact, requiring distillation-based recalibration. Two-bit reasoning is viable when the evaluation measures reasoning, and most published evidence does not. Consumer-tier memory footprints can hold reasoning-capable models. https://arxiv.org/abs/2610.34886

- Grade: A-
- Bucket: quantization-compression
