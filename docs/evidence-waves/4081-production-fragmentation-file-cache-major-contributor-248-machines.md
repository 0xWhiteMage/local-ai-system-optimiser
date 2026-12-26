# Wave: entry 4081 (2026-12-26)

## 4081. production measurement across 248 machines identifies file cache and page reclamation as major fragmentation contributors: fragmentation degrades performance 50 to 500 percent through failed hugepage creation — measurement — https://arxiv.org/html/2401.03523

- Grade: A+ (production measurement study)
- Bucket: linux-memory. The fragmentation production taxonomy documented: the kernels own caching subsystem is the primary fragmenter making fragmentation an intrinsic consequence of normal operation not a pathology — memory fragmentation is caused by memory management. The cache fragments the memory it manages. Fragmentation is inherent.
