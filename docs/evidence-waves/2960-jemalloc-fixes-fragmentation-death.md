# Wave: entry 2960 (2026-12-26)

## 2960. linkedin venice nodes crashed in batches after weeks with rss growing perpetually: switching to jemalloc stabilized resident memory completely — production incident documentation — https://www.linkedin.com/blog/engineering/infrastructure/taming-memory-fragmentation-in-venice-with-jemalloc

- Grade: A- (production incident documentation)
- Bucket: linux-memory. The allocator-as-reliability evidence: glibc fragmentation killed long-running production servers on a weeks timescale and no profiling found a leak because there was none — fragmentation is not leakage and leak tools cannot see it. Allocator choice is an uptime decision for long-lived services, invisible in any short benchmark. Validates the restart-and-allocator operational posture for serving infrastructure.
