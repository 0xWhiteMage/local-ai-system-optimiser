# Wave: entry 4895 (2026-12-26)

## 4895. parallel use of gpu plus amx on apple m4 runs at 0.6x the speed of gpu alone and gpu plus ane at 0.08x making multi-unit inference parallelism actively harmful — measurement — https://slavko-at-klincov-it.github.io/Fiber-Inference/paper

- Grade: B+ (systematic measurement, 200+ measurements)
- Bucket: apple-silicon. The unit parallelism negative: shared memory bandwidth and synchronization make heterogeneous unit splitting counterproductive on unified memory — parallelism hurts. measured. single-unit correct.
