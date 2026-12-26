# Wave: entry 3206 (2026-12-26)

## 3206. community reproduction on strix halo: disabling iommu yields about 6 percent faster memory reads though inference decode gains only around 2 percent — measurement — https://github.com/lhl/strix-halo-testing/blob/main/llm-bench/README.md

- Grade: C+ (independent measurement)
- Bucket: amd-hardware. The iommu tax on unified memory replicated by a second independent operator: translation overhead is real but small for decode-shaped access. Consistent with the esnet network finding at a different magnitude — iommu cost is access-pattern-dependent. Evidence logged for the record: the change remains prohibited because the security tradeoff is real and the gain marginal.
