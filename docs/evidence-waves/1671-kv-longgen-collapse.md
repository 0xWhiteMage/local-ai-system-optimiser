# Wave: entry 1671 (2026-12-24)

## 1671. kv cache eviction methods collapse on long-generation tasks: streamingllm h2o and pyramidinfer all show substantial degradation on arithmetic reasoning — compression limits measurement — https://arxiv.org/html/2502.01941v1
- Grade: A- (systematic evaluation)
- Bucket: serving-memory. KV compression quality claims are benchmark-dependent: methods that look fine on retrieval benchmarks collapse on long-generation reasoning tasks where error accumulation matters. Corroborates the two-dimensional error accumulation finding — eviction quality cannot be assessed on short-generation benchmarks, and production deployment needs task-specific validation.
