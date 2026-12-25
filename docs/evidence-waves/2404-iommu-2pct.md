# Wave: entry 2404 (2026-12-25)

## 2404. iommu off yields about 6 percent memory bandwidth but 2 percent or less token generation on strix halo: iommu passthrough no benefit — operator measurement — https://github.com/lhl/strix-halo-testing/blob/main/llm-bench/README.md
- Grade: B+ (operator measurement)
- Bucket: amd-memory. The iommu-weakening temptation quantified: even where measurable, the inference benefit is marginal (2 percent) against the security cost — validating the project's prohibition. Note iommu pt mode measured no benefit, contradicting common advice. Real decode workloads don't see the microbenchmark bandwidth delta — another bandwidth-does-not-translate replication.
