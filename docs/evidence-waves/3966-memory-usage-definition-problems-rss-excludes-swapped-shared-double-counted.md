# Wave: entry 3966 (2026-12-26)

## 3966. memory measurement semantics are treacherous: rss excludes swapped pages in use shared memory double-counts across processes and virtual size includes never-touched allocations — measurement — https://spinroot.com/spin/symposia/ws15/SPIN_2015_submission_25.pdf

- Grade: A- (measurement methodology)
- Bucket: measurement. The memory-accounting semantics catalogued: every common memory metric answers a different question and none answer the capacity question directly — monitoring built on rss or vsize mismeasures by construction. Memory observability is definition-dependent. The doctors memory readings need care.
