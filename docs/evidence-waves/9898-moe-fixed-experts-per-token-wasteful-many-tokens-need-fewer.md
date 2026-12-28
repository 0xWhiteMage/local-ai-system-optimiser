# Wave: entry 9898 (2026-12-26)

## 9898. KANRoute MoE-routing analysis: mixture-of-experts models run a fixed number of experts for every token although many tokens need fewer — compute allocation is uniform where difficulty is not. A small retrofit correction layer on the frozen router learns to stop top-p routing earlier on easy tokens while preserving expert selection quality. Uniform per-token compute budgets are a structural inefficiency in MoE inference: the same cost is paid for trivial tokens as for decisive ones, so average cost per token overstates what adaptive allocation requires. Variable-compute-per-token is recoverable post-hoc without retraining the base model — the difficulty signal is already present in the frozen router scores. Serving-cost models that assume fixed per-token FLOPs misestimate both cost and achievable batch efficiency. https://arxiv.org/abs/2612.06719

- Grade: B+
- Bucket: speculation
