# Wave: entry 3806 (2026-12-26)

## 3806. a median production server has 34 percent of memory occupied by unmovable allocations scattered across the address space: compaction cannot form large contiguous regions and fleets resort to automatic reboots — measurement — https://doi.org/10.1145/3579371.3589079

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The unmovable-memory magnitude quantified fleet-wide: unmovable pages are only 7.6 percent by count but scattered so effectively they block contiguous regions everywhere — the variance across machines forces workload placement constraints. Meta reboots servers to resolve fragmentation for critical services. Fragmentation management is an unsolved production problem.
