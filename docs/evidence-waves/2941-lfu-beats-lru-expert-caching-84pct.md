# Wave: entry 2941 (2026-12-26)

## 2941. lfu expert caching is 84.6 percent faster than lru on a6000: frequency beats recency for expert eviction because hot experts stay hot across tokens — measurement — https://arxiv.org/abs/2511.05814

- Grade: B+ (controlled measurement)
- Bucket: serving. The eviction-policy inversion for expert caching: lru's recency assumption fails because expert popularity is stable rather than bursty — frequency captures it, recency thrashes. Cache-policy wisdom does not transfer across workload types: the correct expert-cache policy inverts the correct page-cache default. Another replication that policy optimum is access-pattern-determined.
