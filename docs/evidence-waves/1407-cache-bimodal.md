# Wave: entry 1407 (2026-12-24)

## 1407. production cache hits are bimodal: requests either inherit nearly the whole prefix or almost nothing — partial hits rare — year-long production analysis — https://arxiv.org/html/2608.13573v2
- Grade: A- (production trace analysis)
- Bucket: prefix-caching. Real cache-reuse structure: hit fractions are bimodal — multi-turn sessions inherit nearly their entire prefix while fresh requests hit nothing, with partial hits rare. And the TTFT benefit concentrates in long-input requests: short-input cache hits remove little prefill work and contribute little end-to-end benefit. Cache value is session-structure-dependent, corroborating the workload-aware-eviction evidence.
