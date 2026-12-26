# Wave: entry 2843 (2026-12-26)

## 2843. hipblaslt versus hipblas gains range 0.4-11.9 percent depending on input and output length: highly variable, must simulate own workload to characterize — measurement — https://blog.shisa.ai/posts/tuning-vllm-mi300x/

- Grade: B+ (controlled measurement)
- Bucket: amd-platform. The blas-backend gain is workload-shape-dependent even in sign-magnitude: same hardware same model, the gain varies 30-fold across input-output length combinations. Backend selection advice must carry the workload dependency — always-on is right here only because downside is absent, not because magnitude is predictable. Free performance with unpredictable size.
