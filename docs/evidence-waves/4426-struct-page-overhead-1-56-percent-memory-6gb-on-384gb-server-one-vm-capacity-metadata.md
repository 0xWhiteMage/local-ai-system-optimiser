# Wave: entry 4426 (2026-12-26)

## 4426. struct page metadata occupies 1.56 percent of memory exceeding 6gb on a 384gb server equivalent to one or more sellable vms: kernel metadata overhead scales with capacity — measurement — https://arxiv.org/abs/2511.09961

- Grade: B+ (production measurement)
- Bucket: linux-memory. The metadata tax quantified: kernel page structures consume a fixed proportion of all memory making large-memory systems pay capacity for bookkeeping — metadata taxes 1.56 percent. Scales with capacity. Hidden cost.
