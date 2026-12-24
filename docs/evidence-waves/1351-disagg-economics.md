# Wave: entry 1351 (2026-12-24)

## 1351. disaggregation does not cost double resources when elastic: faster phases plus instance recycling offset the duplication — shuffleinfer measurement — https://acm-stag.literatumonline.com/doi/full/10.1145/3732941
- Grade: A (peer-reviewed, multi-workload evaluation)
- Bucket: disaggregation. The naive doubling assumption refuted: disaggregated systems can use LESS aggregate resource-time than coupled ones because each phase runs faster on dedicated instances and idle instances can recycle across roles. Disaggregation economics are about utilisation shape, not instance count.
