# Wave: entry 2115 (2026-12-25)

## 2115. glibc arena count collapses when threads are pinned before malloc: affinity-aware core counting yields 8 arenas maximum — deserialization 10x slower from lock contention — glibc bug evidence — https://sourceware.org/pipermail/glibc-bugs/2023-October/055549.html
- Grade: A- (documented glibc bug with reproduction)
- Bucket: memory-allocator. The pinning-allocator interaction documented: arena_get uses schedulable cores not total cores — pinning threads early caps arenas at 8, recreating the lock contention arenas exist to prevent. Directly relevant to inference serving that pins threads for numa or cache reasons: the performance-minded configuration silently creates allocator contention. MALLOC_ARENA_MAX is the manual correction.
