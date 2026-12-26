# Wave: entry 4864 (2026-12-26)

## 4864. cxl memory random reads cost 520ns average versus 45ns local dram but sequential reads cost only 65ns because hardware prefetch hides the latency making cxl penalty access-pattern-dependent — measurement — https://www.vldb.org/pvldb/vol18/p3119-weisgut.pdf

- Grade: A- (peer-reviewed controlled measurement, VLDB)
- Bucket: linux-memory. The cxl penalty is pattern-shaped: sequential access nearly free while random pays 11x making tiering outcomes workload-determined — prefetch hides. access-shaped. not uniform.
