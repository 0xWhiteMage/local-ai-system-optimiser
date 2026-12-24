# Wave: entry 1198 (2026-12-24)

## 1198. persistent-frequency kv eviction reaches 1.9x lru hit rate on production traces; workload-aware policy selection wins all four workload families — PREFER — https://doi.org/10.1109/isai-nlp71652.2026.11833437
- Grade: A (peer-reviewed, production-trace validated simulator plus live 8-seed engine experiments)
- Bucket: kv-eviction. Rigorous eviction-policy study: persistent-frequency eviction closes 14-27% of the LRU-to-reference gap on production traces, reaching 1.9x LRU's hit rate at conversation workloads — but loses on recency-heavy agent loops. An advisor simulating a workload sample selects the winning policy in all four tested workload families. Eviction policy is workload-dependent and measurable in advance: the workload-aware selector beats any static choice.
