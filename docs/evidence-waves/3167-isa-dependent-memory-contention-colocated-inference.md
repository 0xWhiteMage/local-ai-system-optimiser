# Wave: entry 3167 (2026-12-26)

## 3167. memory contention in colocated cpu inference is isa-dependent: avx throughput falls 49 percent at three instances while non-avx falls only 1 percent — wider vector units saturate controllers sooner — measurement — https://doi.org/10.5753/eradse.2026.32781

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The colocation-hazard mechanism nailed: vectorized kernels generate memory traffic so much faster that they hit contention thresholds at lower instance counts — faster code is more fragile under sharing. Explains unpredictable multi-tenant inference degradation: the performance interaction depends on which isa paths the engines use. Another replication that microarchitecture details dominate deployment arithmetic.
