# Wave: entry 3552 (2026-12-26)

## 3552. production measurements show prefix cache hits reduce ttft visibly only for long-input requests while even near-full hits on short inputs remove little prefill work: caching latency benefit is input-length-conditional — measurement — https://arxiv.org/abs/2608.13573

- Grade: B+ (production measurement)
- Bucket: kv-cache. The cache-value heterogeneity documented in production: request-level reuse is strongly bimodal — most requests hit nearly nothing or nearly everything — and the payoff concentrates in long inputs where prefill is expensive. Cache capacity allocated to short-input reuse is capacity wasted. Eviction policy should weigh input length not just recency.
