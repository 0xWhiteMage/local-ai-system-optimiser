# Wave: entry 2697 (2026-12-26)

## 2697. vllm incorrect non-torch memory measurement: allocated-bytes excludes cudaMalloc memory that cannot be released — memory reserved is the correct measure — upstream correction — https://github.com/vllm-project/vllm/pull/11809

- Grade: B+ (upstream correction)
- Bucket: measurement-methodology. Even production serving engines measured their own memory wrong for years: torch allocated_bytes excludes partially-used cudaMalloc blocks, so non-torch memory was systematically mismeasured and KV-cache budgets mis-sized. The allocator-accounting subtlety chain (allocated versus reserved versus driver-visible) means every memory measurement must name which quantity it reports — replication of the measurement-infrastructure-first finding inside the engines themselves.
