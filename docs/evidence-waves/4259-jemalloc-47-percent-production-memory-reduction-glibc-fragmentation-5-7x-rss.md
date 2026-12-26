# Wave: entry 4259 (2026-12-26)

## 4259. jemalloc reduces production memory by 47 percent versus glibc with 5.7x steady-state rss difference under identical load: allocator choice is a major memory capacity decision — measurement — https://www.refine.ink/blog/jemalloc-fragmentation

- Grade: B+ (production measurement)
- Bucket: linux-memory. The allocator impact quantified: glibc fragmentation wastes half of memory making allocator selection a first-order capacity decision — allocator choice is capacity. Glibc hoards. Jemalloc releases.
