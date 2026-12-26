# Wave: entry 3253 (2026-12-26)

## 3253. agentic prefix reuse measured in production traces: main agents hit 97.5 percent exact-prefix reuse but sub-agents rewrite 26 percent of requests — cache effectiveness is agent-architecture-dependent — measurement — https://arxiv.org/abs/2612.11419

- Grade: A- (production trace analysis)
- Bucket: serving. The agent-cache structure quantified: orchestration patterns determine cache economics — multi-agent designs with rewriting sub-agents sacrifice most of the caching benefit that single-agent designs keep. Prefix cache hit rate is a workflow-design outcome, not just a serving feature. Cache-aware agent architecture is a first-order cost decision.
