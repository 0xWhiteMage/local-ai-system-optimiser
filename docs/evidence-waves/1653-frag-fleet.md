# Wave: entry 1653 (2026-12-24)

## 1653. fleet-scale memory fragmentation measured: 23 percent of production servers cannot allocate even one 2mb contiguous page, 59 percent cannot do 32mb — contiguitas meta measurement — http://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf
- Grade: A (peer-reviewed ISCA, fleet-scale)
- Bucket: memory-management. Fragmentation at production scale is worse than anyone assumed: across tens of thousands of Meta servers, nearly a quarter cannot form even a single 2MB hugepage. Dynamic 1GB page allocation is practically impossible in production. Any hugepage-dependent optimization silently degrades fleet-wide — the fragmentation tax is the default state, not the exception.
