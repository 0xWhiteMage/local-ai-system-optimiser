# Wave: entry 4185 (2026-12-26)

## 4185. cuda context existence forces full sm clock at zero utilization adding 26-67 watts per gpu while vram allocation has no measurable effect: idle inference power is configuration-induced not memory-induced — measurement — https://arxiv.org/html/2605.23918v2

- Grade: A- (production telemetry measurement)
- Bucket: power. The parking tax mechanism confirmed: idle gpu power is caused by driver state not resident memory making memory-based power management ineffective and driver configuration the correct lever — idle power is context-induced. Memory is innocent. Context is the culprit.
