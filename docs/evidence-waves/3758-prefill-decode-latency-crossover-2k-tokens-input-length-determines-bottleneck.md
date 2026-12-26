# Wave: entry 3758 (2026-12-26)

## 3758. latency dominance crosses from decode to prefill at around 2000 input tokens: decode dominates short inputs while prefill dominates long — the bottleneck is input-length-dependent — measurement — https://arxiv.org/pdf/2512.01644

- Grade: A- (systematic measurement)
- Bucket: inference-physics. The phase-crossover documented: optimization effort must target different phases depending on workload input length because the dominant cost flips — decode latency per step stays stable with input length while prefill grows quadratically. There is no single inference bottleneck. Tuning targets shift with workload shape.
