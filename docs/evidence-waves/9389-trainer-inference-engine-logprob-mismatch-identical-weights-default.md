# Wave: entry 9389 (2026-12-26)

## 9389. RL numerical correctness measured: the trainer and inference engine compute different token log-probabilities despite identical weights, prefixes, and scoring settings — training-inference mismatch is the default, not an edge case; eliminating it requires explicit numerical contracts over batching/sharding choices, and doing so improves training stability and model quality. https://arxiv.org/abs/2612.27534

- Grade: A
- Bucket: correctness
