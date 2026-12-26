# Wave: entry 4500 (2026-12-26)

## 4500. cache eviction policy improvement diminishes to 1-2 percent ttft reduction as cache size grows making capacity the dominant factor not eviction algorithm — production measurement — https://arxiv.org/abs/2606.21238

- Grade: B+ (production trace measurement)
- Bucket: serving. The cache size dominance documented: eviction policy matters only when cache is small making memory capacity the primary cache optimization — size dominates policy. 1-2 percent at scale. Capacity wins.
