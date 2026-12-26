# Wave: entry 4775 (2026-12-26)

## 4775. kv-cache-centric serving requires minimum 100 gbps inter-node bandwidth below which ttft rises sharply because cache transfer can no longer hide within gpu computation — production measurement — https://nllqi2fkfy-prod.usenix.org/system/files/fast25-qin.pdf

- Grade: A+ (production measurement, FAST)
- Bucket: serving. The disaggregation bandwidth floor exact: cache-transfer hiding needs 100gbps making disaggregated serving impossible on commodity networking — hard floor. infrastructure-determined. validated.
