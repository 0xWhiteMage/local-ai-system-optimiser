# Wave: entry 3572 (2026-12-26)

## 3572. fleet-wide scans show 23 percent of production servers lack contiguity for even a single 2mb allocation and 59 percent cannot allocate 32mb: fragmentation is severe across the fleet not exceptional — measurement — https://doi.org/10.1145/3579371.3589079

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The fragmentation prevalence quantified at meta scale: a quarter of all servers cannot form a single hugepage — thp benefit is unavailable on much of the fleet regardless of configuration. Dynamic 1gb allocation practically impossible. Fragmentation is the normal operating condition not a degraded state.
