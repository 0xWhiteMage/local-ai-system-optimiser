# Wave: entry 4202 (2026-12-26)

## 4202. 23 percent of production servers cannot allocate even a single 2mb contiguous block rising to 59 percent for 32mb: memory fragmentation is severe across the fleet making hugepage allocation unreliable in production — measurement — https://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A+ (meta fleet measurement)
- Bucket: linux-memory. The fragmentation severity quantified at scale: a quarter of servers cannot form even minimal hugepages making thp benefits theoretical for most production machines — fragmentation is the default state. Contiguity is rare. Hugepages are theoretical.
