# Wave: entry 4465 (2026-12-26)

## 4465. memory-mapped io on distributed file systems is 3-10x slower than local because page-granularity network io underutilizes high-speed networks and deferred writeback incurs expensive distributed flushes — measurement — https://www.usenix.org/system/files/osdi26-he-yongchao.pdf

- Grade: A- (peer-reviewed measurement, OSDI production)
- Bucket: linux-memory. The mmap network penalty documented: page-granular io mismatches network granularity making mmap fundamentally wrong for distributed storage — mmap mismatches network. Granularity wrong. Local only.
