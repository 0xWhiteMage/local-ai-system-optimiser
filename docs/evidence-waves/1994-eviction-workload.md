# Wave: entry 1994 (2026-12-25)

## 1994. prefix cache eviction policy is workload-dependent: persistent-frequency closes 14-27 percent of the lru-to-optimal gap but loses on recency-heavy agent loops — validated simulator plus live engine — https://doi.org/10.1109/isai-nlp71652.2026.11833437
- Grade: A- (controlled simulator validation plus live measurement)
- Bucket: kv-cache. The eviction evidence refined: no single policy dominates — lru wins on recency-heavy workloads, frequency wins on conversation-resumption, and an advisor that samples the workload picks correctly every time. Once again the correct configuration is computable from the workload, not universal. Engine-owned, but the measurement frame (simulate your own trace before choosing) is the actionable guidance.
