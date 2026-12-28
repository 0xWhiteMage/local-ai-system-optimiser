# Wave: entry 10039 (2026-12-26)

## 10039. Tactile token-pruning evaluation across four downstream tasks and multiple ViT sizes on NVIDIA Jetson edge hardware: subtracting the no-contact reference image and applying Otsu thresholding before the first transformer block automatically determines which tokens carry signal — up to 88 percent of input tokens can be pruned while largely retaining task performance, achieving 3.5x inference speedup on the largest backbone. No manually chosen retention rates needed: the reference subtraction makes the information-bearing tokens directly measurable rather than learned or guessed. Sensory inputs are mostly background: the information density of tactile images is so low that nearly nine-tenths of computation is spent on patches containing no contact. Edge deployment economics depend on input-structure exploitation — the pruning criterion is computable before the expensive computation begins, so the savings are real end-to-end rather than shifted into the pruning machinery. Domain structure beats model compression when the input itself is compressible. https://arxiv.org/abs/2612.40345

- Grade: A-
- Bucket: quantization-compression
