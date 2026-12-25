# Wave: entry 2387 (2026-12-25)

## 2387. cuda memory availability on gb10 tracks memfree not memavailable: page cache unusable by cuda until reclaimed — kernel reclaims too slowly for model loads — oom despite gigabytes available — measured — https://github.com/aliaholes/gb10-field-notes
- Grade: A- (operator measurement with reproduction)
- Bucket: gb10-memory. The unified-memory allocation trap quantified: cuda sees only truly-free memory, so page cache backed by readable files blocks allocations even though linux calls it available. A service needing 12gb oomed repeatedly with 41gb available — drop_caches fixed it instantly. Operator workaround: drop caches before model start. This is a real operational gotcha on gb10 with a mechanism, reproduction, and remedy — strong doctor-advisory candidate.
