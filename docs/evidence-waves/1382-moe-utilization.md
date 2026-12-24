# Wave: entry 1382 (2026-12-24)

## 1382. moe compute utilization structurally lower than dense: 35.1 versus 65.7 percent maximum prefill mfu in matched workloads — resource-profile analysis — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download
- Grade: A- (systematic cross-workload measurement)
- Bucket: moe-serving. MoE's utilization penalty quantified: in matched workload lanes dense models reach 65.7% MFU in batched prefill while sparse MoE peaks at 35.1% S-MFU — expert routing fragments compute into smaller less-efficient units. MoE trades utilization for parameter economy: the bytes-saved-vs-compute-fragmented tradeoff is measurable in utilization directly.
