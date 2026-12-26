# Wave: entry 3447 (2026-12-26)

## 3447. access-pattern-guided hugepage placement removes 81.7 percent of thp memory overhead while preserving 95.3 percent of the speedup: measurement-driven selection beats policy defaults — measurement — https://lkml.indiana.edu/2010.2/03481.html

- Grade: A- (upstream kernel measurement)
- Bucket: linux-memory. The thp middle path demonstrated: knowing which regions actually benefit recovers nearly all the gain at a fifth of the cost — the problem was never hugepages but blind application. Validates the experimental user-selectable shape: informed per-region choice is optimal but requires access-pattern knowledge the static policy lacks.
