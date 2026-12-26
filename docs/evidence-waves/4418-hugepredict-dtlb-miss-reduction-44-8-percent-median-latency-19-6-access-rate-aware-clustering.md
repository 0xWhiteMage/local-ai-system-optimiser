# Wave: entry 4418 (2026-12-26)

## 4418. access-rate-aware hugepage clustering reduces dtlb misses 44.8 percent lowering median latency 19.6 percent versus tcmalloc across warehouse-scale applications — measurement — https://acm-stag.literatumonline.com/doi/full/10.1145/3828161.3857872

- Grade: A (production measurement, Google warehouse-scale)
- Bucket: linux-memory. The hugepage positive evidence hardened: access-rate-aware allocation captures most hugepage benefit confirming the upside is real but requires application-level redesign — hugepages help when designed. Access rates matter. Allocator-owned.
