# Wave: entry 3529 (2026-12-26)

## 3529. kv cache reuse time and probability are diverse across all requests but predictable within specific request categories: workload-aware eviction outperforms generic policies because reuse structure is category-conditional — measurement — https://www.usenix.org/conference/atc25/presentation/wang-jiahao

- Grade: A- (production characterization, major cloud provider)
- Bucket: kv-cache. The reuse-predictability structure documented in production: aggregate statistics hide per-category regularity so workload-generic eviction misranks — single-turn reuse matters as much as multi-turn contradicting the standard assumption. The ideal cache size is moderate meaning eviction quality dominates capacity beyond a point. Cache policy should key on request category.
