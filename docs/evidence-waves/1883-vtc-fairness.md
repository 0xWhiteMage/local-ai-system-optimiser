# Wave: entry 1883 (2026-12-25)

## 1883. vtc fairness scheduler proves a 2x tight bound on service difference while remaining work-conserving — rate-limit fairness causes under-utilization when capacity is spare — osdi measurement — https://nllqi2fkfy-prod.usenix.org/system/files/osdi24-sheng.pdf
- Grade: A (peer-reviewed with proofs)
- Bucket: serving-reliability. The fairness-utilization tradeoff formalized: naive rate limits waste capacity because they cannot distinguish fairness from idleness. Scheduling fairness in serving is definable and achievable without utilization loss — but only with token-cost-aware scheduling, which no os-level mechanism can provide. Another validation that serving performance lives in the engine scheduler, not the os.
