# Wave: entry 2532 (2026-12-25)

## 2532. speculative expert prefetching achieves 88 percent hit rates at only 5 percent cache capacity: 34.7 percent ttft reduction — apple research measurement — https://machinelearning.apple.com/research/specmd-expert-prefetching
- Grade: A- (vendor research measurement)
- Bucket: inference-architecture. The expert-offloading viability quantified: tiny caches suffice when prediction is good — memory-constrained moe inference is a prediction problem more than a capacity problem. Supports the moe-offload feasibility evidence with vendor-grade measurement. Cache sizing heuristics validated: small fractions of model memory capture most hits.
