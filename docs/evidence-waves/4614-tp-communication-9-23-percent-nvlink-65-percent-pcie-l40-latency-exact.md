# Wave: entry 4614 (2026-12-26)

## 4614. tensor parallelism communication accounts for 9-23 percent of end-to-end latency even over nvlink and up to 65 percent on pcie-connected l40 gpus making interconnect the parallelism cost determinant — measurement — https://arxiv.org/html/2412.04964

- Grade: B+ (controlled measurement)
- Bucket: serving. The tp cost interconnect-dependent exact: nvlink keeps communication at 20 percent while pcie inflates it to 65 percent making tensor parallelism harmful on pcie consumer systems — pcie tp costs 65 percent. nvlink 20 percent. Interconnect decides.
