# Wave: entry 2326 (2026-12-25)

## 2326. co-located inference degradation is isa-dependent: avx+f16c throughput falls 49 percent at 3 instances while no-avx falls 1 percent — what degrades first is not bandwidth — measurement — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (controlled measurement)
- Bucket: cpu-inference. The co-location analysis depth: ipc falls before dram saturates — the degradation mechanism is contention-mediated not bandwidth-capped. Faster isas degrade faster under co-location because they hit contention sooner. Throughput scaling under multi-instance inference is instruction-set-dependent: another hidden variable in capacity planning.
