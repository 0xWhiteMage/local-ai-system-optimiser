# Wave: entry 4124 (2026-12-26)

## 4124. mmap random reads fluctuate wildly with millions of tlb shootdowns per second while direct io maintains constant bandwidth: mmap is unstable for random access database workloads — measurement — https://www.vldb.org/cidrdb/papers/2022/p13-crotty.pdf

- Grade: A+ (cidr peer-reviewed measurement)
- Bucket: linux-memory. The mmap instability quantified: random access through mmap generates millions of tlb shootdowns per second with wild bandwidth fluctuation while direct io is stable making mmap unsuitable for random database access — mmap stability is access-pattern-dependent. Tlb shootdowns are mmap tax. Direct io is stable.
