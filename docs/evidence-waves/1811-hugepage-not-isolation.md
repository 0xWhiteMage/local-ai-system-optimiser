# Wave: entry 1811 (2026-12-25)

## 1811. hugepages negligible against host-cpu co-location interference in vllm serving: 2mb pages leave all latency metrics within noise, dtlb misses drop only 16 percent for python-dominated working sets — blink interference measurement — https://arxiv.org/abs/2604.07609
- Grade: A- (controlled measurement, peer-reviewed)
- Bucket: memory-management. IMPORTANT qualification of the hugepage value: the glibc 21% win addresses the engine's own fault pathology, but hugepages do NOT protect serving from host co-tenants — the interference mechanism is scheduler/cache-level, not translation-level. Python-dominated working sets get limited TLB reach from 2MB pages anyway. Hugepages are an allocation-pattern fix, not an isolation mechanism — two distinct problems requiring distinct tools.
