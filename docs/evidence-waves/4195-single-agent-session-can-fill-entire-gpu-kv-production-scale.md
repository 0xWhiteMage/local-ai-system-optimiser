# Wave: entry 4195 (2026-12-26)

## 4195. a single agent session kv working set can fill an entire gpu in production workloads: agent memory consumption is per-session unbounded making capacity planning session-count-limited — measurement — https://arxiv.org/abs/2610.22863

- Grade: A- (production measurement)
- Bucket: serving. The session memory scale documented: individual agent sessions can consume gpu-scale memory making agent serving capacity fundamentally session-count-limited — one session one gpu. Agent memory is unbounded. Capacity is session-determined.
