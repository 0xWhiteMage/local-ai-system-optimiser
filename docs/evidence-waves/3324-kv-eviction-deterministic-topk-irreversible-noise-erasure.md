# Wave: entry 3324 (2026-12-26)

## 3324. deterministic top-k kv eviction converts a single below-cutoff step into permanent erasure of subtly important tokens that direct attention cannot single out from noise — analysis — https://aclanthology.org/2026.emnlp-main.1642.pdf

- Grade: A (peer-reviewed analysis)
- Bucket: kv-cache. The eviction-irreversibility mechanism: token importance is noisy per step but eviction is forever — deterministic selection amplifies estimation noise into permanent loss. Stochastic inclusion probabilities match dense attention within one point at 80 percent eviction while deterministic methods lose retrieval capability. Eviction quality is a statistical process not a ranking problem.
