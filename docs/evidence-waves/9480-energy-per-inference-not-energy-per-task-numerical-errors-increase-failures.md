# Wave: entry 9480 (2026-12-26)

## 9480. Robot-inference energy measurement: reducing energy per inference call does not reduce energy per successful task — numerical errors from precision reduction increase task failures and slower inference prolongs execution, so the correct optimisation target is energy per successful task; quantization sensitivity varies across action classes, model layers, and weights versus activations, and changing numerical precision changes the workload itself, shifting which GPU frequency-power-cap operating point is favourable. https://arxiv.org/abs/2610.08444

- Grade: A-
- Bucket: power-governance
