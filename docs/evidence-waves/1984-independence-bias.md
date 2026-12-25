# Wave: entry 1984 (2026-12-25)

## 1984. repeating measurements before statistical independence is reached produces biased variance estimates: warmup and autocorrelation must be characterized first — rigorous benchmarking methodology — https://doi.org/10.1145/2464157.2464160
- Grade: A (peer-reviewed methodology)
- Bucket: measurement. The repetition fallacy formalized: more repetitions of a biased measurement yield a tighter confidence interval around the wrong number. Iterations are only valid after the system reaches an independent state — initialization effects, warmup, and autocorrelation between successive iterations all bias naive statistics. Directly relevant to inference benchmarking: tokens/s measured during the first seconds of generation or immediately after model load is not steady state.
