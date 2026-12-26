# Wave: entry 4425 (2026-12-26)

## 4425. kv cache end-to-end speedup increases from 1.34x to 8.62x with context length but apparent speedup changes substantially under memory pressure: cache benefit is workload and residency dependent — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: B+ (controlled measurement)
- Bucket: serving. The cache speedup variability documented: kv cache benefit scales with context but collapses under memory pressure making caching value system-state-dependent — caching is conditional. Pressure degrades. Benefit varies 8x.
