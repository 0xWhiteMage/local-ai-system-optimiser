# Wave: entry 4424 (2026-12-26)

## 4424. only 7.6 percent of individual 4kb pages are unmovable but scattering makes 34 percent of 2mb hugepage regions unmovable: fragmentation amplification is structural — measurement — https://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A (production fleet measurement, Meta, ISCA)
- Bucket: linux-memory. The scattering amplification quantified: sparse unmovable allocations poison 4.5x their proportion of hugepage regions making fragmentation worse than raw counts suggest — scattering amplifies. Small counts poison. Structure matters.
