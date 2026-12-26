# Wave: entry 3276 (2026-12-26)

## 3276. batched prefill peaks at only 65.7 percent model flops utilization for dense and 35.1 percent for moe even in the best workload lane: compute utilization ceilings are structural — measurement — https://dr.ntu.edu.sg/bitstreams/3323e286-031f-4170-a5c2-fc59db04adc1/download

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-compute. The prefill compute ceiling measured across four workload lanes: even ideal compute-bound phases waste a third to two-thirds of peak — kernel inefficiency and memory staging are intrinsic. Moe wastes more in prefill but less in decode bandwidth. Utilization expectations must be calibrated against measured ceilings, not spec peaks: capacity models using peak flops overestimate hardware by 1.5-3x.
