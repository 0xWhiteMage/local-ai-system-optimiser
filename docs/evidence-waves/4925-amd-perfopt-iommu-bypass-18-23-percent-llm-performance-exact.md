# Wave: entry 4925 (2026-12-26)

## 4925. amd iommu performance optimization bypassing translation for igpu memory access lifts ai llm performance 18-23 percent on radeon integrated graphics in linux 7.4 — measurement — https://www.phoronix.com/review/amd-perfopt

- Grade: B+ (controlled measurement, Phoronix, multiple Ryzen systems)
- Bucket: amd-linux. The iommu translation tax measured: address translation overhead costs a fifth of igpu inference throughput making vendor-managed bypass valuable — kernel upgrade wins. driver-owned correct.
