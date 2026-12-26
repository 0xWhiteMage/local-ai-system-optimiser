# Wave: entry 4186 (2026-12-26)

## 4186. decode phase tensor core activity averages below 30 percent and sm issue below 10 percent: gpu compute is essentially idle during decode making compute optimization futile for decode-heavy serving — measurement — https://arxiv.org/abs/2607.29575

- Grade: A- (controlled measurement)
- Bucket: serving. The decode compute idleness quantified: tensor cores and instruction issue are mostly inactive during decode confirming that decode is purely memory-bound and compute investment is wasted — decode compute is idle. Tensor cores sleep. Memory is everything.
