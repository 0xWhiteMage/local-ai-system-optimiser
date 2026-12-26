# Wave: entry 4452 (2026-12-26)

## 4452. ksm increases cpu utilization by 14-65 percent when co-running with redis with memcmp and xxhash consuming 38 percent of ksm cpu cycles — measurement — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The ksm interference quantified: deduplication scanning degrades co-located applications significantly making ksm a noisy neighbor — ksm interferes heavily. Scanning taxes neighbors. Cpu cost real.
