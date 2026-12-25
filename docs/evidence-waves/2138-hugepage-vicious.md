# Wave: entry 2138 (2026-12-25)

## 2138. hugepage pollution fragmentation degrades the migration benefit itself: as fragmentation via pollution increases, migration overhead dominates hugepage benefits — measurement analysis — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The vicious cycle formalized: hugepages fragment memory, fragmentation forces migration, migration costs grow until they eat the tlb benefit. Self-defeating dynamics mean hugepage value is uptime-dependent — long-running fragmented systems benefit least. More evidence the thp question cannot be answered at boot time; the operating point drifts.
