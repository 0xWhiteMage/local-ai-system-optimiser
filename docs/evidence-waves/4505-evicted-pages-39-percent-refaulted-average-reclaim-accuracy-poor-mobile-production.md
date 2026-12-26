# Wave: entry 4505 (2026-12-26)

## 4505. 39 percent of evicted pages are refaulted on average making reclaim victim selection fundamentally inaccurate with more than 60 percent of refaults from background processes — production measurement — https://dl.acm.org/doi/full/10.1145/3714409

- Grade: A- (production measurement, mobile fleet)
- Bucket: linux-memory. The reclaim inaccuracy documented: nearly 40 percent of evictions are wrong making memory management inherently wasteful under pressure — reclaim is 39 percent wrong. Refaults dominate. Victim selection poor.
