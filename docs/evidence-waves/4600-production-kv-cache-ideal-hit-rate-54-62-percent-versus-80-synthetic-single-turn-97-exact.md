# Wave: entry 4600 (2026-12-26)

## 4600. ideal kv cache hit rates on production traces are 54-62 percent versus over 80 percent on synthetic workloads with single-turn requests contributing 97 percent of hits on api workloads contradicting the multi-turn belief — production measurement — https://arxiv.org/html/2506.02634

- Grade: A- (production measurement, Aliyun)
- Bucket: serving. The cache-hit reality correction: production reuse is lower than synthetic benchmarks suggest and single-turn api traffic dominates hits making cache engineering workload-specific — production hits 54-62 percent. Synthetic inflates. Single-turn dominates.
