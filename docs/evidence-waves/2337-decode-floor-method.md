# Wave: entry 2337 (2026-12-25)

## 2337. decode step time decomposed per kernel: swiglu mlp dominates weight footprint at 407 of 470 mb per block — floor ratio measurable per hardware-model cell — systematic study — https://arxiv.org/html/2605.30571v1
- Grade: A- (systematic measurement)
- Bucket: inference-architecture. The decode floor methodology: step time floor is computable as bytes-over-bandwidth, and observed-over-floor ratio measures how close engines get. Mlp weights dominate the traffic not attention. Provides the measurement framework for evaluating any engine's memory efficiency — the gap between floor and observed is the software quality measure.
