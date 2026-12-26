# Wave: entry 2959 (2026-12-26)

## 2959. two dgx sparks measured: tensor parallel beats pipeline parallel 2.01x at concurrency 1 and 1.65x at 32 despite ethernet not nvlink — cross-node all-reduce inside cuda graph only 55 microseconds — operator measurement — https://github.com/JacobWillson13/dgx-spark-cluster

- Grade: B+ (controlled operator measurement)
- Bucket: gb10. The conventional-wisdom inversion measured on spark pairs: tp within-server pp across-servers guidance fails because the interconnect arithmetic differs — 200gbe at 1.7 microseconds is fast enough that tp communication costs less than pp idle time. Decode hits 87.7 percent of the memory ceiling in tp2. Parallelism strategy is interconnect-arithmetic not folklore — replicates the measure-dont-assume pattern.
