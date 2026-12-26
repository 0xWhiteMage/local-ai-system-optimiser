# Wave: entry 4167 (2026-12-26)

## 4167. soft page fault latency spans orders of magnitude across 15 distinct kernel code paths with fragmentation significantly worsening all workloads: memory allocation cost is path-dependent not constant — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (usenix measurement)
- Bucket: linux-memory. The page fault path diversity documented: allocation cost depends on which kernel path executes making memory management overhead highly variable and fragmentation a universal multiplier — fault cost is path-determined. Memory allocation is not constant-cost. Fragmentation multiplies everything.
