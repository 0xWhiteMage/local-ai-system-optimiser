# Wave: entry 3878 (2026-12-26)

## 3878. chunked prefill token budgets trade first-token latency for decode smoothness as exact mirror images: a 256-token budget costs 13.9x ttft penalty for 7.6x shorter stalls — measurement — https://doi.org/10.1145/3857383

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunk-budget tradeoff quantified precisely: small budgets force prompts to prefill across many steps while capping decode stalls at one chunk-processing time — median itl unaffected either way. The trade is user-experience-shaped: interactive smoothness versus time-to-start. No budget is universally correct because it allocates pain between two latency metrics.
