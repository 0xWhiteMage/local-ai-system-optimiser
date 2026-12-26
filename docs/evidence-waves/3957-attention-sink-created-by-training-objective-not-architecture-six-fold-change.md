# Wave: entry 3957 (2026-12-26)

## 3957. attention sinks are created by the training objective not architecture: training to predict every position leaves 31.6 percent attention on the first token versus 4.9 percent for final-position training — measurement — https://arxiv.org/abs/2609.08574

- Grade: A- (controlled measurement)
- Bucket: kv-cache. The attention-sink origin discovered: sink mass is a training artifact meaning eviction strategies exploiting sinks depend on training choices that can change — cache eviction heuristics built on sink behavior are brittle to model iteration. Attention sink exploitation is model-version-fragile.
