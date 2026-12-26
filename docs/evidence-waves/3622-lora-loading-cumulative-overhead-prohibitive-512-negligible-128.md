# Wave: entry 3622 (2026-12-26)

## 3622. adapter loading overhead is negligible at 128 concurrent loras but becomes prohibitively high at 512 as cumulative loading cost scales faster than traffic: multi-lora serving has a scaling cliff — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc25-li-suyi-toppings.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The lora scaling ceiling documented: per-request loading costs multiply with adapter count because popularity skew means cold adapters dominate at scale — the system hits a wall where loading consumes the capacity it enables. Adapter count is a memory-and-latency capacity decision not just a feature. Merging-based approaches pay 29 percent decode instead.
