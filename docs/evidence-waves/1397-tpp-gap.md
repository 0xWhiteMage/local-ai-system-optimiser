# Wave: entry 1397 (2026-12-24)

## 1397. default linux tiered memory management leaves 18 percent on the table: transparent page placement closes the gap to under 1 percent — tpp measurement — https://dl.acm.org/doi/10.1145/3582016.3582063
- Grade: A (peer-reviewed production-fleet evaluation, mainline-merged)
- Bucket: memory-tiering. The tiered-memory performance hole quantified: Linux default management of CXL-tiered memory performs 18% worse than application-transparent page placement done well (TPP) — which itself reaches within 1% of an all-local-memory ideal. Hot/cold page placement is a first-order performance problem in tiered systems, and the kernel default is measurably insufficient — though TPP's improvements are now largely mainline.
