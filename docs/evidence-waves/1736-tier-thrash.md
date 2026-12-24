# Wave: entry 1736 (2026-12-24)

## 1736. numa hint-fault tiering thrashes when working set outgrows fast tier: repeated promotion-demotion cycles cause severe degradation; adaptive scan period outperforms tpp 4.21x — tiered memory analysis — https://doi.org/10.1145/3748522.3779819
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-tiering. The AutoNUMA harm mechanism extends to tiered memory: hint-fault migration collapses exactly when capacity pressure is highest — the system thrashes precisely when the tiering is most needed. Static scan rates cannot adapt; the failure is structural to fixed-frequency scanning, extending the scan-cost finding to capacity-tiered systems.
