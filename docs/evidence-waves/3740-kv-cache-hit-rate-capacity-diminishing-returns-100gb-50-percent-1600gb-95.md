# Wave: entry 3740 (2026-12-26)

## 3740. kv cache hit rate rises sharply then plateaus with capacity: 100gb yields 0.50 hit rate, 400gb 0.86, but 1600gb only 0.95 — capacity planning has a knee — measurement — https://arxiv.org/abs/2609.27746

- Grade: A- (production measurement)
- Bucket: kv-cache. The cache capacity knee measured in production: hit-rate returns diminish steeply past a workload-dependent capacity so over-provisioning cache memory buys little — the knee location is workload-shaped requiring measurement per deployment. Cache sizing is a measurement problem not a rule-of-thumb. Memory beyond the knee is wasted capacity.
