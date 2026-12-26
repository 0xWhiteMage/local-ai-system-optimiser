# Wave: entry 4248 (2026-12-26)

## 4248. decode compute utilization is only 6.5-12.7 percent for dense models: gpu compute is essentially idle during decode confirming decode is purely memory-bound — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (controlled measurement)
- Bucket: serving. The decode compute idleness quantified: less than 13 percent of gpu compute is used during decode making compute optimization pointless for decode — decode is memory not compute. Gpu is idle. Memory is the limit.
