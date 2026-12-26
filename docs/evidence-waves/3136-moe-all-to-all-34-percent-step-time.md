# Wave: entry 3136 (2026-12-26)

## 3136. all-to-all communication takes 34.1 percent of step time in distributed moe: expert parallelism communication is a first-order cost even on fast interconnects — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc23-li-jiamin.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: tensor-parallel. The moe distribution tax quantified: expert parallelism trades compute efficiency for communication volume — the sparse compute advantage is partially spent synchronizing experts. Explains why moe scaling efficiency is worse than dense scaling despite less compute per token. MoE economics are interconnect-dependent, another replication that architecture performance is deployment-dependent.
