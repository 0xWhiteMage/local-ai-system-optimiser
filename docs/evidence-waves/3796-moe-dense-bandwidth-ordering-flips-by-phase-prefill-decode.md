# Wave: entry 3796 (2026-12-26)

## 3796. bandwidth utilization ordering between dense and moe models flips by phase: dense lower in every prefill lane but higher in every decode lane — utilization profiles are architecture-phase interactions — measurement — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download

- Grade: B+ (systematic measurement)
- Bucket: inference-physics. The utilization interaction documented: moe sparsity changes which resource binds in which phase so no single resource characterization describes a model — prefill compute utilization reaches only 65.7 percent dense and 35.1 percent moe even at best. Model architecture determines the resource profile not just the scale. Capacity planning must be per-architecture-per-phase.
