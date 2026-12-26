# Wave: entry 3599 (2026-12-26)

## 3599. transparent memory offloading saved 20-32 percent of total memory across millions of production servers for over a year: cold memory really is cold and harvestable at fleet scale — measurement — https://dlnext.acm.org/doi/10.1145/3503222.3507731

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The largest-scale validation of memory overcommit: a fifth to a third of provisioned memory is reclaimable in production without application harm — headroom is systematically over-provisioned fleet-wide. Memory savings of this magnitude dwarf any kernel tuning. The opportunity is in workload-aware reclamation not static configuration.
