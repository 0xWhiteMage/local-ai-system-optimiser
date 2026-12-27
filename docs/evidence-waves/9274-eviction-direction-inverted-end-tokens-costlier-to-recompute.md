# Wave: entry 9274 (2026-12-26)

## 9274. Eviction direction inverted for agent workloads: recomputing KV for tokens near the end of a sequence is substantially more expensive than earlier tokens because their attention computation involves longer histories — preserving shared prefixes and evicting from the BEGINNING of the remaining history while retaining the cached suffix beats end-eviction; recomputation cost is position-dependent. https://arxiv.org/abs/2611.00391

- Grade: A-
- Bucket: memory-hierarchy
