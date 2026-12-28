# Wave: entry 9697 (2026-12-26)

## 9697. Solver measurement on NVIDIA B300: when mixed-precision iterative refinement fails to converge, the standard FP64 fallback costs an order of magnitude more than the refinement it replaces on GPUs with weak native FP64 — and provides far more accuracy than refinement requires; one or two slice levels beyond FP32, about 32-40 bits total, restore convergence, making adjustable-precision factorization up to 6.6x faster than native FP64. Precision requirement is problem-dependent and much lower than worst-case fallback assumptions: accuracy provisioning should match the convergence requirement, not the maximum representable, especially where hardware FP64 is weak. https://arxiv.org/abs/2612.31671

- Grade: A-
- Bucket: measurement-validity
