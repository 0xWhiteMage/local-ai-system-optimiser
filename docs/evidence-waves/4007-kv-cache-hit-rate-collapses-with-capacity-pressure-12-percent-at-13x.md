# Wave: entry 4007 (2026-12-26)

## 4007. prefix cache hit rate collapses predictably with capacity pressure: at 13x working-set-to-capacity ratio hit rate falls to 12-14 percent from 89 percent at 0.4x — cache capacity determines achievable hit rate — measurement — https://arxiv.org/html/2609.19657

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The hit-rate capacity curve quantified: cache effectiveness is arithmetic in the working-set-capacity ratio not the eviction policy — small kv pools cannot hit regardless of policy making memory capacity the primary cache variable. Cache policy is second-order to capacity. Memory size determines cache value.
