# Wave: entry 4741 (2026-12-26)

## 4741. pre-pagedattention serving systems stored actual token states in only 20.4-38.2 percent of kv memory with internal fragmentation consuming 57 percent while paged designs reach 96 percent utilization — measurement — https://arxiv.org/abs/2309.06180

- Grade: A+ (peer-reviewed measurement, SOSP)
- Bucket: serving. The fragmentation revolution exact: contiguous allocation wasted two-thirds of kv memory making paging not a refinement but a 2-5x capacity multiplication — 20-38% vs 96%. allocation-design-determined. solved in-engine.
