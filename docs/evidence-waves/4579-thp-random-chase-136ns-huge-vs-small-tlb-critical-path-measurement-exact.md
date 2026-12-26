# Wave: entry 4579 (2026-12-26)

## 4579. dependent pointer-chase measurement shows hugepages reduce random-access cost to 136.5ns per access where the tlb sits on the critical path confirming tlb coverage benefits are real for sparse large-memory access — measurement — https://knowsys.tech/blog/transparent-huge-pages

- Grade: C+ (single-system measurement, careful methodology)
- Bucket: linux-memory. The thp positive mechanism isolated: when access is sparse and tlb-bound hugepages genuinely help confirming the benefit is real but access-pattern-dependent — thp helps tlb-bound access. Real but conditional. Pattern-dependent.
