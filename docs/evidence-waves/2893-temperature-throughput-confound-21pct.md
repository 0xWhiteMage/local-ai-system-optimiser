# Wave: entry 2893 (2026-12-26)

## 2893. temperature configuration alone causes 21 percent throughput variance: greedy decoding eliminates probability branch evaluation and artificially accelerates generation — benchmarking reproducibility measurement — https://arxiv.org/html/2605.24217

- Grade: B+ (measurement methodology)
- Bucket: measurement-methodology. The sampling-configuration confound quantified: temperature changes the arithmetic intensity of decode itself, not just output quality — throughput comparisons across different sampling settings measure different workloads. Benchmark reports without sampling configuration are uninterpretable. Another hidden variable joining cache state, compile state, and batching in the measurement-control list.
