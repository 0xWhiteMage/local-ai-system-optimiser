# Wave: entry 4000 (2026-12-26)

## 4000. memory allocator choice produces dramatically different consumption patterns for identical workloads: allocators differ in release behavior fragmentation and scaling making footprint an allocator property — measurement — https://www.adms-conf.org/2019-camera-ready/durner_adms19.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The allocator footprint dependence quantified: rss is partly determined by which allocator the binary links making memory comparisons across systems invalid without allocator control — memory consumption is not purely application-intrinsic. Allocator selection is a capacity variable. Memory footprints are implementation-dependent.
