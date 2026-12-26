# Wave: entry 3902 (2026-12-26)

## 3902. 23 percent of meta production servers lack contiguity for even a single 2mb allocation and 59 percent for 32mb: 1gb pages are practically impossible fleet-wide — measurement — https://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A (isca fleet measurement)
- Bucket: linux-memory. The production fragmentation severity quantified at fleet scale: a quarter of servers cannot form even one hugepage — thp benefits are unreachable for a large fraction of real machines regardless of policy. Hugepage availability is fragmentation-gated not configuration-gated. The thp debate is moot where pages cannot form.
