# Wave: entry 4295 (2026-12-26)

## 4295. median production server has 34 percent of memory occupied by unmovable allocations making hugepage formation impossible on a third of memory: unmovable memory is a structural hugepage blocker — measurement — https://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A (production fleet measurement, Meta)
- Bucket: linux-memory. The unmovable memory quantified: one third of memory is unmovable making hugepage formation structurally impossible regardless of fragmentation — unmovable is structural. Kernel memory blocks hugepages. A third is lost.
