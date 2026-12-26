# Wave: entry 4808 (2026-12-26)

## 4808. cpu-bound workloads benefit from sending larger swap share to nvme while io-bound workloads favor compression because compression taxes cpus making correct backend split inverse to workload type — measurement — https://2025.eurosys.org/posters/final/eurosys25posters-final108.pdf

- Grade: A- (peer-reviewed measurement, EuroSys)
- Bucket: linux-memory. The swap placement inversion: optimal backend depends on which resource is scarce making static zswap-first wrong for cpu-bound inference hosts — inverse placement. workload-shaped. no static winner.
