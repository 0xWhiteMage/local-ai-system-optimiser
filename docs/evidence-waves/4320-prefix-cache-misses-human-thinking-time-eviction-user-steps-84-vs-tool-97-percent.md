# Wave: entry 4320 (2026-12-26)

## 4320. prefix cache hit rate is 95.7 percent overall but user-initiated steps hit only 84 percent versus 97.5 percent for tool-result steps because human thinking time exceeds eviction windows: cache effectiveness is human-paced — measurement — https://tracelab.cs.washington.edu/paper.pdf

- Grade: A- (production workload measurement)
- Bucket: serving. The human-paced cache limitation documented: human thinking time causes eviction making cache hit rates user-behavior-dependent — humans break caches. Tool chains hit. Interactive use misses.
