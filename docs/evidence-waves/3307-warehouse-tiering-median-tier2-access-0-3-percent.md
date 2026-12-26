# Wave: entry 3307 (2026-12-26)

## 3307. production warehouse-scale tiering measurement shows median access ratio to slow memory is 0.3 percent with p95 under 1 percent: cold memory really is cold — measurement — https://doi.org/10.1145/3582016.3582031

- Grade: A (production fleet measurement)
- Bucket: linux-memory. The google two-year fleet study: memory tiering works because production memory access is extremely skewed — most pages are effectively never touched. Validates headroom-based designs: spare capacity harms nothing because it is rarely accessed, while pressure harms everything. Confirms the memory-access bimodality that makes caching and tiering viable at all.
