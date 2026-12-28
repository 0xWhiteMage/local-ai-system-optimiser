# Wave: entry 9929 (2026-12-26)

## 9929. Large-step LLM-pretraining optimization analysis identifying four failures of quadratic theory: the learning rate times maximal Hessian eigenvalue can remain far above the classical stability threshold of 2 while its directional counterpart oscillates around 2; projecting out the leading Hessian eigenvector either triggers severe loss spikes or fails to accelerate; moving along the leading eigenvector achieves surprisingly little loss reduction; and model merging fails to replace learning rate decay despite superior asymptotic convergence on noisy quadratic models. The theory that explains small-step optimization fails exactly where modern training operates: natural prescriptions derived from quadratic intuition do not deliver expected benefits at large step sizes, so optimizer design by quadratic analogy is unreliable in the deployed regime. Stability analysis inherited from classical optimization does not bound LLM training behavior — empirical measurement at real scale is the only ground truth for training dynamics. https://arxiv.org/abs/2612.40275

- Grade: A
- Bucket: measurement-validity
