# Wave: entry 4757 (2026-12-26)

## 4757. scaling expert parallelism leaves per-expert load concentration essentially unchanged because the straggler is intrinsic to routing not placement making ep scaling useless against moe imbalance — measurement — https://arxiv.org/abs/2605.20982

- Grade: B+ (controlled measurement, cross-architecture)
- Bucket: serving. The moe straggler intrinsic confirmed: load concentration does not improve with ep degree because routing imbalance is model-intrinsic making moe serving tax uncorrectable by scale — placement-independent. intrinsic. replication.
