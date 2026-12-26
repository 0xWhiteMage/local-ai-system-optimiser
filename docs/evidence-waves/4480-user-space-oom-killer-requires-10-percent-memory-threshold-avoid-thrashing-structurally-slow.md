# Wave: entry 4480 (2026-12-26)

## 4480. user space oom killing requires memory threshold of 10 percent of node memory to avoid thrashing because delayed sigkill cannot keep pace with allocation making oom killing structurally too slow — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The oom speed limit documented: killing cannot prevent thrashing below 10 percent headroom because detection-to-release delay exceeds allocation rate — oom is too slow. 10 percent floor. Cannot prevent thrash.
