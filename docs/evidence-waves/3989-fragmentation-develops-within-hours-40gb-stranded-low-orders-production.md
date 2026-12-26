# Wave: entry 3989 (2026-12-26)

## 3989. memory fragmentation develops within hours of workload execution: after 2.5 hours nearly 40gb of free memory is stranded in low-order blocks unable to satisfy large allocations — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (production measurement)
- Bucket: linux-memory. The fragmentation timescale documented: memory contiguity degrades on operational timescales of hours not months making fragmentation a continuous pressure rather than an aging phenomenon — fresh-boot advantages evaporate quickly. Fragmentation is workload-driven and fast. Memory layout degrades continuously.
