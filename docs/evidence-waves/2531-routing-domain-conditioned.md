# Wave: entry 2531 (2026-12-25)

## 2531. expert routing is domain conditioned: top 6 expert overlap across workloads only 0.116 mean, top expert differs in 37 of 40 layers — measurement across workloads — https://arxiv.org/html/2610.01950
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The expert-caching workload-dependence mechanized: which experts matter depends on what you're asking — math versus code versus qa route almost disjointly. Expert cache warmup is workload-specific: generic caches miss what matters. Domain-informed initialization motivated with measurement — the model's expert usage is not a static property.
