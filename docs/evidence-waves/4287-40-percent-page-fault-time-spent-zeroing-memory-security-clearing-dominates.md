# Wave: entry 4287 (2026-12-26)

## 4287. up to 40 percent of page fault time is spent zeroing memory for security clearing: memory initialization is a major hidden cost of memory allocation — measurement — https://doi.org/10.1145/2492408.2492414

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The zeroing cost confirmed: memory clearing consumes 40 percent of fault handling time making memory initialization a major hidden cost — zeroing is expensive. Security clearing dominates. Allocation is slow.
