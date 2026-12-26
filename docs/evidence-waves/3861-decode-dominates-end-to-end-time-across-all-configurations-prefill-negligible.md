# Wave: entry 3861 (2026-12-26)

## 3861. decode consistently dominates total inference execution time across all batch sizes and input lengths: increasing output length extends time 13x more than equivalent input because prefill parallelizes — measurement — https://arxiv.org/html/2607.29575

- Grade: B+ (controlled measurement)
- Bucket: serving. The execution-time composition confirmed systematically: decode is the dominant cost at every scale while prefill amortizes — throughput plateaus are decode-bandwidth plateaus. Optimization effort should target decode not prefill. End-to-end inference is a decode problem.
