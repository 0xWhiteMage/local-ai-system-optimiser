# Wave: entry 2421 (2026-12-25)

## 2421. no single kv cache eviction strategy fits all: performance heavily influenced by dataset type — attention-score heavy-hitter tracking dominant for reasoning — benchmark — https://arxiv.org/html/2512.12008
- Grade: A- (controlled benchmark)
- Bucket: inference-architecture. The kv-eviction landscape measured on long reasoning: eviction strategy optima are workload-dependent even within one model. Eviction at low budgets can produce longer reasoning traces — cache compression trades memory for increased inference cost, a non-obvious negative. Eviction configuration is a workload decision with no universal answer; engine-owned but the evidence shapes user guidance.
