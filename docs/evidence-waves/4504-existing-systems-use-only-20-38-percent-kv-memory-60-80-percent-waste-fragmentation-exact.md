# Wave: entry 4504 (2026-12-26)

## 4504. existing llm serving systems use only 20.4-38.2 percent of kv cache memory for actual token states with 60-80 percent wasted to fragmentation and over-reservation — measurement — https://dl.acm.org/doi/10.1145/3600006.3613165

- Grade: A (peer-reviewed measurement, SOSP)
- Bucket: serving. The kv waste foundational: contiguous allocation wastes most memory making pagedattention a capacity multiplication not optimization — 60-80 percent wasted. Fragmentation dominates. Paging essential.
