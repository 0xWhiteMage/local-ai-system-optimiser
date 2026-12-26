# Wave: entry 3139 (2026-12-26)

## 3139. no kv eviction strategy dominates across datasets for non-reasoning models: optimal choice is dataset-dependent even within one model — comprehensive evaluation — https://arxiv.org/html/2512.12008

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The workload-dependence replication in eviction policy: attention-based heavy-hitter retention wins for reasoning models because critical keywords hold high accumulated attention, but non-reasoning workloads scatter importance differently. Another replication of no-universal-answer at the eviction-policy layer: kv management must adapt to workload class.
