# Wave: entry 4519 (2026-12-26)

## 4519. decode dominates latency at short input lengths while prefill becomes dominant beyond a critical length around 2000 tokens making workload composition the latency determinant — measurement — https://arxiv.org/html/2512.01644

- Grade: B+ (controlled measurement)
- Bucket: serving. The phase crossover documented: which phase dominates depends entirely on input length making optimization phase-selection workload-dependent — crossover at 2k tokens. Input determines. Composition matters.
