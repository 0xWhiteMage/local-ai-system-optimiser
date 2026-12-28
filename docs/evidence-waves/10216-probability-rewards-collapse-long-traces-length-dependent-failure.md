# Wave: entry 10216 (2026-12-26)

## 10216. Verifier-free reinforcement learning analysis identifying the Posterior Concentration Phenomenon: the probability of a reference answer conditioned on a reasoning trace often collapses to a low-variance interval as the trace becomes lengthy — producing nearly indistinguishable rewards that make probability-based policy optimization unstable and inefficient exactly on the long-horizon reasoning tasks where verifier-free training is most needed. Reward signal quality is length-dependent: the reward channel saturates as reasoning lengthens, so the training signal disappears where the task is hardest. Probability-based rewards are a measurement instrument with a dynamic range — and long reasoning exceeds it. The concentration-aware fix explicitly accounts for the collapse. Reward-design evidence: reward mechanisms have operating envelopes, and evaluating RL recipes without measuring reward variance across the length distribution misses the failure mode that determines whether training works at scale. https://arxiv.org/abs/2610.01458

- Grade: A
- Bucket: correctness-validation
