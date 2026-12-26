# Wave: entry 4751 (2026-12-26)

## 4751. kv cache transfer in geo-distributed deployments is round-trip-time bound not bandwidth-bound because pagedattention allocates non-contiguous blocks transmitted sequentially collapsing under high rtt like small tcp windows — measurement — https://dl.acm.org/doi/10.1145/3748273.3749196

- Grade: B+ (controlled measurement)
- Bucket: serving. The kv transfer fallacy: abundant bandwidth does not help because block-wise sequential transmission makes rtt the binding constraint — small-window collapse. rtt-bound. disaggregation distance-limited.
