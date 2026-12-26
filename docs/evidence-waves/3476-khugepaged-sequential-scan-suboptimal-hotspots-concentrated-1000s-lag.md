# Wave: entry 3476 (2026-12-26)

## 3476. sequential-scanning hugepage promotion is likely sub-optimal because hotspots concentrate in specific address regions: linux leaves high mmu overhead even after 1000 seconds where access-coverage promotion recovers in 300 — measurement — https://apanwariisc.github.io/publications/asplos-2019-hawkeye/hawkeye-asplos19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The khugepaged scan-order defect documented: the background daemon walks address space uniformly while hot memory clusters — most scans examine cold regions and promotion arrives late where it matters. Background promotion effectiveness is bounded by scan policy not just scan rate. The always-mode benefit is partial by construction.
