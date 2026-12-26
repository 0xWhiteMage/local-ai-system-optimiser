# Wave: entry 3839 (2026-12-26)

## 3839. kv cache hit rate rises steeply then plateaus — 0.50 at 100gb, 0.95 at 1600gb — with predictions matching deployed measurements closely: capacity planning is a knee-finding exercise — measurement — https://arxiv.org/abs/2609.27746

- Grade: A- (production-validated measurement)
- Bucket: kv-cache. The cache-capacity relationship validated against production deployments: hit rate is predictable from workload analysis without testing every capacity — marginal returns diminish sharply past the knee making over-provisioning wasteful. Cache sizing is quantifiable not guesswork. Memory allocation to caching has measurable diminishing returns.
