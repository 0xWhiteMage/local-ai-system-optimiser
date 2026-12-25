# Wave: entry 2345 (2026-12-25)

## 2345. mongodb thp guidance splits exactly at the allocator version boundary: pre-8.0 disable, 8.0-plus enable — vendor documentation — https://www.mongodb.com/docs/manual/tutorial/disable-transparent-huge-pages/
- Grade: A (vendor documentation)
- Bucket: memory-management. The cleanest possible demonstration that thp suitability is allocator-determined: same database, same workload, opposite guidance across a version boundary — the only change is the allocator. Documents that hugepage outcomes are implementation-artifact-dependent. No universal answer exists even within one application over time. Validates the thp target's user-selectable experimental design completely.
