# Wave: entry 9924 (2026-12-26)

## 9924. Formal unlearning analysis reframing the task as optimization under partial information: because the unlearning algorithm lacks the full retained dataset, multiple feasible datasets are consistent with the same partial information, creating algorithm-INDEPENDENT ambiguity floors for both retain-set excess risk and forget-set unlearning risk. For least-squares regression both risks decompose into algorithm-dependent fitting terms plus these floors, and on a two-layer ReLU construction both floors scale as Omega(k) in the forget-set size k. Perfect unlearning is information-theoretically impossible with partial information: no algorithm can distinguish which feasible retained dataset is real, so error on either retained or forgotten data is unavoidable and grows linearly with what is forgotten. Certified unlearning guarantees are bounded by information access, not algorithm quality — deployments promising complete forgetting without full retraining are making claims the mathematics forbids. https://arxiv.org/abs/2612.40003

- Grade: A
- Bucket: security-privacy
