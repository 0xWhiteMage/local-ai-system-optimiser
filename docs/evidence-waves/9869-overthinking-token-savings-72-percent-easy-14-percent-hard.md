# Wave: entry 9869 (2026-12-26)

## 9869. DualGate adaptive early-stopping measurement on Qwen3.5-9B: reasoning models continue thinking after answers stabilize, and KV-cache probing saves 72.1% of total tokens on GSM8K, 43.1% on MATH-500, but only 13.8% on AIME — with paired 95% accuracy-delta lower bounds exceeding -1 percentage point on each, and 1.59x speedup in live tests. The overthinking tax is difficulty-dependent by an order of magnitude: easy problems carry massive redundant deliberation while hard problems use most of what they consume, so uniform token budgets misallocate in both directions. Crucially, convergence does not guarantee correctness — the redundancy-detection and correctness-prediction questions are separable, and stopping rules need both. Token-saving evidence must be stratified by difficulty: aggregate savings numbers overstate what hard workloads can capture. https://arxiv.org/abs/2612.41054

- Grade: A-
- Bucket: quantization-compression
