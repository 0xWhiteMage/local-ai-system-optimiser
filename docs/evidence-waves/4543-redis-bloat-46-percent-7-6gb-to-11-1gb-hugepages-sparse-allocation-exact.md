# Wave: entry 4543 (2026-12-26)

## 4543. redis memory consumption increases 46 percent from 7.6gb to 11.1gb with hugepages due to sparse allocation internal fragmentation making bloat workload-pattern-dependent — measurement — https://www.alexdelis.eu/Publications/MDR-Systor19.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The thp bloat replicated: sparse deletion patterns cause hugepage memory inflation making the cost application-allocation-pattern-dependent — redis bloats 46 percent. Sparse allocation. Pattern determines.
