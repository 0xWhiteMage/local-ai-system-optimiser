# Wave: entry 2194 (2026-12-25)

## 2194. llm inference has no fixed gpu resource profile: prefill compute-utilized, decode bandwidth-utilized, and the balance shifts with prompt structure cache reuse and architecture — four-lane measurement — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download
- Grade: A- (multi-workload measurement)
- Bucket: serving-config. The utilization-shape variability documented across workload lanes: dense versus moe invert bandwidth ordering by phase; workload type changes compute utilization 2x. Single-number utilization targets are meaningless — the correct operating point depends on the traffic mix. Serving dashboards need phase-split metrics; aggregate utilization hides everything.
