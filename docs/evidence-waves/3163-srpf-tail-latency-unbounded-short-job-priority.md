# Wave: entry 3163 (2026-12-26)

## 3163. shortest-remaining-processing-first scheduling maintains good median latency at the cost of unbounded p95 growth: long requests are ignored entirely under load — measurement — https://arxiv.org/html/2503.22562

- Grade: B+ (controlled measurement)
- Bucket: serving. The median-tail tradeoff quantified in llm scheduling: optimizing the median by prioritizing short jobs sacrifices the tail without bound — the classic srpf starvation result replicated in inference serving. Mean and tail optimization are structurally opposed in scheduling, validating per-slo-class scheduling rather than single-metric optimization.
