# Wave: entry 3660 (2026-12-26)

## 3660. sliding window attention retains 34 percent of kv entries but only 37.5 percent of attention mass and 32.5 percent of critical evidence: recency is not importance — measurement — https://doi.org/10.1109/cvaa71532.2026.11782386

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The recency-importance decoupling quantified: tokens attended heavily are not the most recent so window eviction destroys exactly the evidence long-context reasoning needs — retention quality requires importance tracking not position. Window policies preserve fluency while losing memory. Validates the attention-sink fluency findings.
