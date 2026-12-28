# Wave: entry 10174 (2026-12-26)

## 10174. Diffusion-based sequential recommendation framework resolving the efficiency-effectiveness tradeoff: standard diffusion recommenders require multi-step denoising at inference, trading latency for quality. TA-Rec achieves ONE-STEP generation through two-stage training — Temporal Consistency Regularization smoothing during pretraining plus Adaptive Preference Alignment during fine-tuning. The multi-step inference cost of diffusion generation is substantially a training artifact: consistency structure learned in training collapses the sampling chain. Matches the 16-steps-1024-tokens evidence that fewer steps with exact integration beats more steps — iterative-refinement architectures carry removable iteration costs when the training objective anticipates the deployment-time step budget. Step count is a training-design parameter, not an architectural necessity; inference-cost budgets belong in the training objective. https://arxiv.org/abs/2510.17245

- Grade: B+
- Bucket: quantization-compression
