# Wave: entry 4732 (2026-12-26)

## 4732. kv preemption recomputation cost grows quadratically with sequence length while swapping grows linearly making swap faster beyond 4000 tokens yet vllm uses recompute regardless of length — measurement — https://arxiv.org/html/2503.13773v2

- Grade: B+ (controlled measurement)
- Bucket: serving. The preemption crossover exact: recompute is quadratic in context length making long-context serving need swap but engines default to recompute unconditionally — 4000-token crossover. length-dependent. engine policy wrong.
