# Wave: entry 9644 (2026-12-26)

## 9644. Energy-attribution measurement of nearly 34M per-layer values across 11 models on nine GPUs from Turing to Blackwell: layer-wise energy estimators are trained on layers measured in isolation under GPU conditions that differ from the complete model execution — the estimators mismatch actual in-situ behaviour; prefill can account for two thirds of the energy of a run with long prompts, and the NVML power sampler carries a timestamped buffer providing a new reading every 20 ms rather than the commonly assumed one-second average. Component-wise energy accounting must be validated in situ, and standard NVML polling undersamples power dynamics by 50x. https://arxiv.org/abs/2611.40821

- Grade: A
- Bucket: power-governance
