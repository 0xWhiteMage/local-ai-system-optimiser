# Wave: entry 4440 (2026-12-26)

## 4440. prefix cache hit rate reaches 95.7 percent in production coding agent workloads but misses cause 3.8x more tokens to be prefilled with human thinking time triggering eviction — measurement — https://tracelab.cs.washington.edu/paper.pdf

- Grade: A- (production measurement)
- Bucket: serving. The cache hit-miss asymmetry documented: high hit rates hide that misses triple prefill cost making eviction timing the critical cache parameter — hits are high. Misses cost 3.8x. Eviction timing matters.
