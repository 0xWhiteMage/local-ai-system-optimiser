# Wave: entry 3075 (2026-12-26)

## 3075. adding igpu capacity to discrete gpu inference increases capacity but not throughput: 2x discrete alone beats the 3-device split for speed — multi-device measurement on strix halo — https://forum.level1techs.com/t/franken-strix-halo-2x-r9700s-128gb-strix-halo-unified-memory/254736

- Grade: C+ (controlled operator measurement)
- Bucket: amd-hardware. The capacity-throughput decoupling measured on target hardware: heterogeneous device splits inherit the slowest device characteristics per synchronized step — memory pooling does not aggregate bandwidth. Validates amdmem capacity framing: the igpu memory expansion earns capacity, never speed. Multi-device inference is a capacity strategy with a throughput cost.
