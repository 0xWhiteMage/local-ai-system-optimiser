# Wave: entry 4482 (2026-12-26)

## 4482. decode cost per token is 200x prefill at batch size 1 dropping to 16.7x at batch 18 making batch the only effective decode optimization — measurement — https://arxiv.org/abs/2308.16369

- Grade: A- (peer-reviewed measurement, OSDI)
- Bucket: serving. The decode cost ratio exact: single-stream decode is 200x less efficient than prefill making batching the only mathematical escape — decode costs 200x alone. Batch divides cost. Only lever.
