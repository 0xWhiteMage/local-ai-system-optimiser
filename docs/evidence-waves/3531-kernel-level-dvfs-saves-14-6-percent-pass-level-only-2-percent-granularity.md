# Wave: entry 3531 (2026-12-26)

## 3531. kernel-level dvfs saves 14.6 percent of llm energy with 0.6 percent slowdown where pass-level approaches save only 2 percent: frequency-control granularity determines the recoverable waste — measurement — https://dl.acm.org/doi/pdf/10.1145/3801487.3801822

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The dvfs granularity effect quantified: memory-bound kernels inside a compute-bound pass idle the compute units — uniform frequency per pass wastes the difference. Waste is kernel-type-specific so control must be too. Supports the memory-bound-decode clock findings with the granularity mechanism.
