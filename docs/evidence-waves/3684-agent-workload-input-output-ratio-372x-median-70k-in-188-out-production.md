# Wave: entry 3684 (2026-12-26)

## 3684. production agent workloads show median input 70k tokens versus output 188 tokens with input following pareto not zipf distributions: the workload shape is radically input-dominated — measurement — https://arxiv.org/abs/2609.34432

- Grade: A+ (production trace analysis)
- Bucket: serving. The agent input-output asymmetry quantified at scale: 11.69 million requests show reading dominates writing 372-to-1 making agent serving a prefill-and-cache problem not a decode problem — decode optimization misses the dominant cost. Coding agents read back 126k prefix while appending 857. Serving economics are input-side economics.
