# Wave: entry 1274 (2026-12-24)

## 1274. amd_iommu off gains 6 percent on synthetic memory reads but only ~2 percent on real inference decode; iommu=pt gains nothing — strix halo testing — https://raw.githubusercontent.com/lhl/strix-halo-testing/main/llm-bench/README.md
- Grade: B+ (controlled comprehensive benchmark sweep with statistical repetition)
- Bucket: iommu. The IOMMU-off benefit shrinks from synthetic to real workloads: memtest_vulkan shows 6% faster memory reads but llama.cpp decode gains only ~2% — and iommu=pt provides no benefit at all. Synthetic microbenchmark gains overstate real inference impact: end-to-end measurement is required before accepting any low-level tuning, consistent with the project's prohibition on automating IOMMU weakening.
