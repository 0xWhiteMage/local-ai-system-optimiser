# Wave: entry 10287 (2026-12-26)

## 10287. Null-test result in continual reinforcement learning plasticity research: orthogonal regularization mitigates loss of plasticity — but analysis reveals regularization can preserve plasticity EVEN WHEN the target singular values come from a randomly initialized matrix rather than the network's own initialization. The mechanism is not what the method names suggest: preserving distance-to-random-structure works as well as preserving distance-to-own-structure, so the benefit is the constraint geometry itself, not the specific values protected. Null controls expose wrong mechanistic stories: a regularizer that works for reasons unrelated to its motivation is still a working regularizer, but follow-up design guided by the wrong story will misoptimize. Matches the random-profiles reweighting evidence (10147): mechanistic leverage claims require null-target controls before the mechanism can be believed. Also confirmed: keeping update magnitudes consistent across hidden layers improves performance — uniformity of update geometry matters more than the anchored values. https://arxiv.org/abs/2612.41191

- Grade: A
- Bucket: correctness-validation
