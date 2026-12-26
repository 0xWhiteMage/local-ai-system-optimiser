# Wave: entry 3054 (2026-12-26)

## 3054. hugepage management performs useless page migration due to unmovable kernel pages: eliminating it reduces mysql max latency 30x and compaction cost up to 99 percent — measurement — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation-management pathology mechanized: the kernel cannot distinguish movable from unmovable pages during compaction, so it migrates pages that will immediately fail — pure waste scaling with fragmentation. The hugepage latency cost is not inherent to hugepages but to the implementation. Explains variance in thp evidence across kernel versions: the implementation quality moved over time.
