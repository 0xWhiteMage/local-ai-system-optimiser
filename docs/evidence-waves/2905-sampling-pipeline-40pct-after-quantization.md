# Wave: entry 2905 (2026-12-26)

## 2905. after quantizing moe experts 4x the logits sampling pipeline becomes the largest decode cost at 34-40 percent: full-vocabulary passes with entropy computed twice per step — profiling measurement — https://arxiv.org/abs/2611.21852

- Grade: A- (peer-reviewed profiling)
- Bucket: decode-physics. The bottleneck migration demonstrated: quantize the experts and the sampler becomes the bottleneck — optimization whack-a-mole quantified. The sampling pipeline costs are pure waste in this case: entropy computed twice per step, full-vocabulary passes for statistics nobody needs. Decode cost decomposition must be re-measured after every optimization — the bottleneck moves.
