# Wave: entry 1817 (2026-12-25)

## 1817. access-rate-aware hugepage management at warehouse scale yields only 2.9 percent ipc improvement over tcmalloc — google-scale production measurement — https://doi.org/10.1145/3828161.3857872
- Grade: A- (warehouse-scale production measurement)
- Bucket: memory-management. Reality-check on hugepage ceiling: even with perfect access-rate-aware management at warehouse scale, the total IPC prize is single-digit — corroborating the cpu-inference 2.5% measurement. Hugepages are a real but small lever everywhere; the dramatic wins (21%) come specifically from fault-storm pathologies, not from translation efficiency in general.
