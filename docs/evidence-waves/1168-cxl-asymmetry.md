# Wave: entry 1168 (2026-12-24)

## 1168. cxl memory asymmetry: load latency 2x ddr5 but store visibility equal; writers-on-cxl cost readers 11 percent versus 44 — R/W CACHE — https://dl.acm.org/doi/pdf/10.1145/3833142.3833181
- Grade: A (peer-reviewed, dual-socket testbed with real CXL Type-3 devices, 10-rep steady-state)
- Bucket: cxl-memory. Measured CXL 2.0 characteristics: read latency 218ns vs DDR5 110ns (2x), but store-visibility latency within 1ns because the store buffer absorbs the fabric round-trip; non-temporal stores double CXL write throughput. Co-locating writers with readers costs DDR5 readers 44% bandwidth but CXL writers only 11% — write-heavy traffic belongs on CXL, read-heavy on DDR5, a placement asymmetry exploitation with a provably-bounded optimal policy.
