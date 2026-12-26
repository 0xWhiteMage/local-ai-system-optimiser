# Wave: entry 6231 (2026-12-26)

## 6231. upstream ollama analysis finds uniform kv cache size estimation wrong for hybrid layer models causing scheduler to evict runners unnecessarily making engine capacity accounting errors operationally damaging — upstream analysis — https://github.com/ollama/ollama/pull/19327

- Grade: B+ (upstream analysis)
- Bucket: engine-evidence. Capacity accounting errors costly: wrong kv estimates cause spurious evictions making accurate memory accounting serving critical — engine evidence.
