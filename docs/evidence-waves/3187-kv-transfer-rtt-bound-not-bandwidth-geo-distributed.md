# Wave: entry 3187 (2026-12-26)

## 3187. kv cache transfer is round-trip-time-bound not bandwidth-bound in geo-distributed deployments: sequential transmission of non-contiguous paged blocks collapses like tcp small windows — measurement — https://dl.acm.org/doi/10.1145/3748273.3749196

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The kv-transfer bottleneck inversion: the community assumed bandwidth-bound and invested in fast interconnects, but block-wise transmission is latency-bound — abundant bandwidth sits unused. Memory layout interacts with network transport: paged attention fragmentation propagates into transfer inefficiency. Disaggregation viability is distance-dependent, another no-universal deployment answer.
