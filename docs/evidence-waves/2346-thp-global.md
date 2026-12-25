# Wave: entry 2346 (2026-12-25)

## 2346. thp cannot be controlled per-process: system-wide setting affects all applications — vendor documentation — https://www.mongodb.com/docs/manual/tutorial/disable-transparent-huge-pages/
- Grade: A (vendor documentation)
- Bucket: memory-management. The structural reason thp policy is hard: one global setting for divergent applications — the host's most sensitive workload dictates the setting for all. Madvise mode exists precisely because of this: per-region opt-in. The madvise-dominant evidence aligns: madvise is the only mode that respects per-application differences.
