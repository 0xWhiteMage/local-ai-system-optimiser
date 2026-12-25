# Wave: entry 2604 (2026-12-25)

## 2604. inference workload bursts break reactive autoscaling: per second arrival coefficient of variation up to 2.27, rates spike 25x within seconds, per request cost varies 100x — production azure trace analysis — https://doi.org/10.61784/adsj03036
- Grade: A- (production trace analysis)
- Bucket: inference-architecture. The capacity planning problem quantified from production traces: llm demand is far burstier than conventional services and a request is not a unit of work — cost varies two orders of magnitude per request. Reactive scaling is late by construction when cold start is minutes. Inference capacity must be proactive or overprovisioned — headroom is structural not waste, validating the capacity cliff evidence from the operational side.
