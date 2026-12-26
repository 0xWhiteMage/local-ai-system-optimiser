# Wave: entry 3578 (2026-12-26)

## 3578. cpu-based ksm incurs 3.3x geometric-mean performance degradation on co-running applications rising to 3.7x for redis because comparison and checksum work contends for cores: the dedup tax falls on tenants — measurement — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The ksm interference cost quantified at datacenter relevance: memory savings are paid in cpu and cache pollution on whatever shares the host — a latency-sensitive inference service is exactly the victim profile. Ksm configurability cannot escape the scan cost on cpu. Validates leaving ksm outside recommendations.
