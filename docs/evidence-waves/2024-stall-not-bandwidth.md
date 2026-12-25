# Wave: entry 2024 (2026-12-25)

## 2024. cpu inference throughput collapse precedes bandwidth saturation: dram never exceeds theoretical peak while throughput drops 49 percent — stall time not bandwidth exhaustion is the cause — controlled measurement — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (controlled measurement with hardware counters)
- Bucket: cpu-inference. The bandwidth-bound model of cpu inference is incomplete: collapse happens before saturation, driven by memory-stall time and llc contention — and once threads exceed physical cores scheduling overhead jumps 126x in one step. Explains the thread-cliff mechanism: it is not bandwidth sharing but latency amplification. Confirms thread-count tuning is about staying below the cliff edge, not finding a bandwidth optimum.
