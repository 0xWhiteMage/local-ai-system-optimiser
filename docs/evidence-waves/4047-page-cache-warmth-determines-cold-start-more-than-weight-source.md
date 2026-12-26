# Wave: entry 4047 (2026-12-26)

## 4047. cold start time depends more on page cache warmth than weight source: cached weights with cold page cache cost more than downloaded weights landing warm — memory state dominates io source — measurement — https://www.digitalocean.com/community/conceptual-articles/cold-start-latency-on-serverless-inference

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The cache-warmth inversion documented: weight locality is meaningless without page cache residency because cold reads dominate the loading path — memory warmth not storage architecture determines load time. Page cache state is load performance. Io optimization misses the point.
