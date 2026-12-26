# Wave: entry 3973 (2026-12-26)

## 3973. workload-aware kv cache eviction reduces queued ttft by 28.3-41.9 percent versus baseline policies through knowledge of reuse patterns: cache policy is a latency lever in production — measurement — https://arxiv.org/html/2506.02634v5

- Grade: A (usenix atc production measurement)
- Bucket: serving. The cache-policy leverage quantified in production: eviction decisions translate directly into user-visible latency through hit-rate differences — cache policy engineering is worth a third of queuing delay. Serving latency is partly policy-made. Cache eviction is a first-order optimization surface.
