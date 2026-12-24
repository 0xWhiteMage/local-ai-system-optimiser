# Wave: entry 1292 (2026-12-24)

## 1292. production llm workloads are bursty and the burstiness itself drifts: cv exceeds 1, poisson fits poorly, no universal model exists — servegen nsdi — https://nllqi2fkfy-prod.usenix.org/system/files/nsdi26-xiang-servegen.pdf
- Grade: A (peer-reviewed, four months, billions of requests, multiple datacenters)
- Bucket: workload-characterization. Production arrival characterization at scale: inter-arrival coefficients of variation exceed 1 (bursty) but vary over time — workloads continuously bursty for days can turn stable — and no single process model (Gamma, Weibull, Poisson) fits universally. Poisson-based capacity planning is optimistic under real burstiness, increasingly so near saturation: SLO margins must absorb the modeling error.
