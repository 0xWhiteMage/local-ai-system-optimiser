# Wave: entry 9890 (2026-12-26)

## 9890. ConciseQuant W4A4 measurement on Qwen3.5-9B under a 10,000-token budget: low-bit quantization causes reasoning models to compute the right answer internally yet exhaust their generation budget before emitting the thinking delimiter — the answer exists in the residual stream but the termination never fires — and penalizing only excess positive shift along the reflection direction (using the full-precision model at matched prefixes as reference) improves strict final-answer accuracy from 48.2% to 56.4% with inference graph, bit allocation, and decoding policy unchanged. Quantization damage is partly a termination pathology, not a knowledge pathology: the capability survives compression while the stopping behavior does not, so accuracy-at-budget understates the knowledge the quantized model actually has. Evaluation without budget awareness confuses the two failure modes. Termination behavior must be separately validated for compressed models — correct-internal-state is not correct-output. https://arxiv.org/abs/2612.24291

- Grade: A-
- Bucket: quantization-compression
