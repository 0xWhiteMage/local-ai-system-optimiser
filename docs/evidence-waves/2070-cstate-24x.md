# Wave: entry 2070 (2026-12-25)

## 2070. deep c-states cost 2.4x request latency at low utilization: bursty workloads pay sleep-wake latency on every request — warehouse-scale measurement — https://skanev.org/papers/iiswc14ep.pdf
- Grade: A (peer-reviewed warehouse-scale measurement)
- Bucket: cpu-power. The idle-power-versus-latency tradeoff quantified at scale: at low qps cores sleep deeply and every request pays wake latency — the inverse-intuitive result that low load means high latency. Bursty inference (interactive single-user) is exactly the affected shape: requests arrive to a sleeping machine. Explains part of the first-token-after-idle cost. C-state management is latency-relevant for interactive inference — but disabling them costs power continuously, a genuine tradeoff.
