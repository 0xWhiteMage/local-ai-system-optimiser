# Wave: entry 3853 (2026-12-26)

## 3853. joint kv cache and weight compression achieves 68-78 percent total memory reduction at 1-3 percent accuracy cost but the pareto frontier is model-specific: joint optimization is required because techniques interact — measurement — https://aclanthology.org/2026.eacl-industry.9.pdf

- Grade: A- (systematic measurement)
- Bucket: kv-cache. The joint-optimization evidence: compression techniques are not independently composable because their effects interact — the pareto-optimal configuration differs across qwen, llama, and mistral. Memory optimization is a multi-dimensional search not a single knob. No universal compression configuration exists.
