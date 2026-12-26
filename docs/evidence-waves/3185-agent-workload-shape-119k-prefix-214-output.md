# Wave: entry 3185 (2026-12-26)

## 3185. coding agent production workload: median step is 119k prefix tokens 875 append and only 214 output — human think time between turns causes cache misses costing 3.8x extra prefill — production measurement — https://arxiv.org/abs/2606.30560

- Grade: A- (production measurement)
- Bucket: serving. The agent workload shape measured in production: inference is overwhelmingly prefix-read-dominated with tiny outputs — decode speed barely matters while cache retention across human pauses is the cost driver. Cache eviction timeouts interact with human reading speed: the memory system must hold context across minute-scale human think time. Agent serving economics are prefix-cache economics.
