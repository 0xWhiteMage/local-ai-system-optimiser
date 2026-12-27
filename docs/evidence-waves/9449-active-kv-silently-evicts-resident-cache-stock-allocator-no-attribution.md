# Wave: entry 9449 (2026-12-26)

## 9449. KV allocator probe evidence: when active live KV and resident reusable KV cannot both fit, stock vLLM allocation silently evicts resident cache with no attribution — write no-admit prevents the active request from caching itself but still allows it to evict residents; the loss of reusable cache is unreported in stock engines, so hit-rate regressions can appear without any visible eviction decision. https://arxiv.org/abs/2605.24259

- Grade: B+
- Bucket: memory-hierarchy
