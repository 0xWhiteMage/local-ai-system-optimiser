# Wave: entry 3928 (2026-12-26)

## 3928. hugepages reduce tlb miss rates 72-97 percent with energy savings more significant than performance gains — 20 percent runtime reduction translating to 27 percent energy reduction — measurement — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The hugepage energy dimension documented: address translation elimination saves more energy than time because page walks are pure overhead — thp benefits are workload-dependent but where pages form the energy case is stronger than the speed case. Tlb misses burn power not just time. Translation overhead is doubly expensive.
