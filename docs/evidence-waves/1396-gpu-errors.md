# Wave: entry 1396 (2026-12-24)

## 1396. gpu memory errors are concentrated not uniform: one gpu accounted for 73 percent of page-retirement failures fleet-wide — summit case study — https://dl.acm.org/doi/fullHtml/10.1145/3650200.3656615
- Grade: A (peer-reviewed extreme-scale fleet measurement, 28K GPUs over 2+ years)
- Bucket: hardware-reliability. GPU memory error epidemiology: system-wide mean time between double-bit errors 70.7 hours on Summit, but errors concentrate massively — a single GPU produced 73.3% of all page-retirement failures in one job, and only a small fraction of the fleet ever errors. Error rates are per-device properties not fleet statistics: monitoring per-GPU error counts identifies bad apples, and retirement-failure cascades can be application-induced by repeatedly accessing failed pages.
