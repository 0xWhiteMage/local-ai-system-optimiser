# Wave: entry 3113 (2026-12-26)

## 3113. hugepage allocation consistently costs hundreds of microseconds even on fresh systems due to zeroing: the thp fault-time cost has a fixed floor independent of fragmentation — kernel tracing — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed kernel measurement)
- Bucket: linux-memory. The zeroing tax quantified: security-mandated memory clearing scales with page size, so hugepages pay 512x the zeroing of base pages at fault time — the hugepage latency floor exists even with perfect fragmentation. Part of why thp interactive harm is structural: the cost is inherent to size, not just state. Hugepage benefits must overcome a guaranteed per-fault cost.
