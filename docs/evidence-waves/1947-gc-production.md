# Wave: entry 1947 (2026-12-25)

## 1947. instagram-class python deployments disable or tune gc because cycle collection pauses are multi-second at scale: rippling measured 2-4 second gc pauses behind p99 latency — production incident analysis — https://www.rippling.com/blog/the-garbage-collector-fights-back
- Grade: B+ (production incident retrospective)
- Bucket: python-runtime. Independent production replication of the gc tail: multi-second pauses at third-generation collection, invisible in p50 but dominant in p99. The generational design means the worst pauses grow with heap size — exactly what happens as inference workers accumulate kv-cache-side objects. Gc behavior is a heap-size-dependent latency variable that worsens over process lifetime.
