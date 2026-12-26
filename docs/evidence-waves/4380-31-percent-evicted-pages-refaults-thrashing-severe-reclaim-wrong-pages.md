# Wave: entry 4380 (2026-12-26)

## 4380. 31 percent of all evicted pages are subsequently refaulted meaning reclaim routinely evicts the wrong pages: memory reclamation is demonstrably poor at identifying cold memory — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The refault rate quantified: a third of evictions are immediately wrong making reclaim victim selection fundamentally inaccurate — reclaim errs constantly. Thrashing is systemic. Cold identification fails.
