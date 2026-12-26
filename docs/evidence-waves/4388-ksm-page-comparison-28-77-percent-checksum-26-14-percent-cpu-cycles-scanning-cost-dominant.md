# Wave: entry 4388 (2026-12-26)

## 4388. ksm cpu cycles are dominated by page comparison 28.77 percent and checksum computation 26.14 percent: memory deduplication cost is scanning-compute-dominated — measurement — https://doi.org/10.1145/3127479.3131616

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The ksm cost decomposition quantified: deduplication scanning burns cpu on comparison and checksums making memory sharing a cpu-for-memory tradeoff — scanning costs cpu. Savings need adaptivity. ksm negative confirmed.
