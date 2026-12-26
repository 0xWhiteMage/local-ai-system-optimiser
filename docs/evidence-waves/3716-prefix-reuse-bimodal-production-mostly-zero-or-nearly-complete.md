# Wave: entry 3716 (2026-12-26)

## 3716. production cache reuse is strongly bimodal with most requests seeing either little-to-no reuse or nearly complete prefix reuse: partial hits are rare because requests either inherit context or start fresh — measurement — https://arxiv.org/pdf/2608.13573

- Grade: A+ (production trace analysis)
- Bucket: kv-cache. The reuse distribution shape documented over a year of production: cache effectiveness is a binary outcome per request not a spectrum — multi-turn structure determines everything. Cacheability differs sharply across models with comparable traffic because invocation patterns differ. Average hit rates conceal the bimodal reality.
