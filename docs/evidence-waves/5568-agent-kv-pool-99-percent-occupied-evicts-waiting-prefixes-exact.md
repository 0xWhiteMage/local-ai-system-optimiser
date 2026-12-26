# Wave: entry 5568 (2026-12-26)

## 5568. at 16 concurrent agents running requests hold up to 99 percent of the kv pool evicting waiting agents cached prefixes forcing 16 million extra prompt tokens computed per hour making cache capacity the agent serving bottleneck — production trace measurement — https://zenodo.org/records/24457433/files/FastPath_Agentic_Recipe_HL1_v7.pdf

- Grade: A- (production trace measurement)
- Bucket: serving-evidence. The agent cache eviction tax exact: agent concurrency destroys prefix caching making kv capacity the scaling limit — production measured.
