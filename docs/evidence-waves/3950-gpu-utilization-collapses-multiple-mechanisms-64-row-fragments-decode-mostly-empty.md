# Wave: entry 3950 (2026-12-26)

## 3950. sm utilization collapses several mechanisms into one misleading number: hopper executes small-batch decode in fixed 64-row fragments so decode can look compute-saturated while filling only a small fraction with real tokens — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (controlled measurement)
- Bucket: measurement. The utilization decomposition deepest yet: the counter is not wrong but collapses fragment fill occupancy stalls wave quantization and kernel selection into one figure — high utilization during decode can coexist with mostly-empty compute. Gpu utilization is uninterpretable without decomposition. Retires utilization as a capacity metric with mechanism-level evidence.
