# Wave: entry 4766 (2026-12-26)

## 4766. tracking unmovable pages eliminates useless migration reducing compaction cost up to 99 percent improving application performance 2.3x and reducing mysql maximum latency 30x — measurement — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203

- Grade: A- (peer-reviewed measurement, ASPLOS)
- Bucket: linux-memory. The compaction waste anatomy: most compaction work is useless migration of unmovable pages making the cost an artifact of missing information not inherent — 99% waste removable. information-limited. kernel-fixable.
