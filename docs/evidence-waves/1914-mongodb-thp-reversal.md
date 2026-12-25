# Wave: entry 1914 (2026-12-25)

## 1914. mongodb reverses its own thp guidance at version 8.0: upgraded tcmalloc improves performance with thp enabled — the canonical disable-thp vendor now says enable — vendor documentation — https://www.mongodb.com/docs/manual/tutorial/disable-transparent-huge-pages/
- Grade: A+ (vendor documentation, versioned reversal)
- Bucket: memory-management. The strongest evidence yet that thp advice is application-version-dependent, not universal: the database vendor most cited for thp-never now recommends thp for its own product post-8.0 because the allocator changed. Redis still documents the fork-cow latency mechanism for never. The same kernel setting is correct and incorrect for the same product depending on allocator version — the thp target's user-selectable design with conservative default is validated again: no kernel-level default can be right for software that disagrees with itself across versions.
