# Wave: entry 1523 (2026-12-24)

## 1523. memory clock effects are universal at the bottom of the range but sign-inverting at the top: every workload slows 163-224 percent at low emc while the realistic upper range spans plus 45 to minus 9 percent — jetson governor measurement — https://arxiv.org/html/2606.16106v3
- Grade: A- (controlled DVFS measurement, readback-verified clocks)
- Bucket: memory-clock. The memory-clock effect's strange shape: stepping memory clock down to its floor triples latency for EVERY workload (even L2-resident compute, +224%) — universal memory-fabric coupling. But in the realistic upper range effects span +45% (bandwidth-bound decode) to -9.1% (L2-resident GEMM runs FASTER at lower memory clock). Memory-clock tuning is workload-signed in the operating range and universally catastrophic below it.
