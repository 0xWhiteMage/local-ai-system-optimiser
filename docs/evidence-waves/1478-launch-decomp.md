# Wave: entry 1478 (2026-12-24)

## 1478. kernel launch latency is multi-component not single-number: cpu launch overhead, submission, and execution-start latency compose differently per kernel size — icpp measurement — https://www.hpcs.cs.tsukuba.ac.jp/icpp2019/data/posters/Poster17-abst.pdf
- Grade: B+ (controlled microbenchmark decomposition)
- Bucket: gpu-mechanics. Launch-overhead decomposition: total kernel latency splits into CPU launch overhead, submission latency, and execution — composing differently for small vs large kernels. Empty-kernel measurements underestimate the marginal cost of additional kernels. Overhead accounting requires measuring the marginal launch, not the isolated one: microbenchmark methodology shapes the conclusion.
