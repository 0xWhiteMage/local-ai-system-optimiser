# Wave: entry 1687 (2026-12-24)

## 1687. the iotlb wall quantified: iommu-on caps 200gbps networking at 150gbps with cpu never exceeding 60 percent — translation misses, not compute, are the bottleneck — overcoming measurement — https://pmc.ncbi.nlm.nih.gov/articles/PMC10280580/
- Grade: A (peer-reviewed measurement)
- Bucket: io-virtualization. IOMMU translation overhead is measurable and binding at high rates: throughput linearity breaks at 130 versus 160 Gbps, and the CPU-idle-yet-capped signature proves the bottleneck is IOTLB misses (~420-520 per MiB at standard MTU). Yet DPDK measurements show near-zero average impact with good buffer reuse — the IOMMU tax is buffer-management-dependent. IOMMU weakening is correctly prohibited here: the real fix is buffer locality, and the tax is workload-shaped.
