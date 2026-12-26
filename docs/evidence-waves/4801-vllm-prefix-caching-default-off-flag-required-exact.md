# Wave: entry 4801 (2026-12-26)

## 4801. vllm prefix caching requires explicit enable-prefix-caching flag with lru block eviction at 16-token default blocks making the largest prefill optimization opt-in not default — documentation — https://arxiv.org/html/2609.19657

- Grade: B+ (documentation, measured)
- Bucket: serving. The opt-in optimization: automatic prefix caching is disabled by default making many deployments pay full prefill cost unknowingly — opt-in only. flag required. configuration-determined.
