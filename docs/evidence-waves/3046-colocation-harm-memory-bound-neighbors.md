# Wave: entry 3046 (2026-12-26)

## 3046. llm inference colocation harm depends on the neighbor workload class: memory-bound co-runners heavily degrade llm performance through shared cache and bandwidth while compute-bound ones cause minimal degradation — measurement — https://pact2026.github.io/program/papers/pact26-final130.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The interference asymmetry quantified: because llm decode is bandwidth-bound, its sensitivity to neighbors is bandwidth-mediated — a quiet neighbor in compute terms can be a loud one in memory terms. Utilization-based colocation decisions measure the wrong resource. Capacity isolation for inference means memory bandwidth isolation, not compute isolation.
