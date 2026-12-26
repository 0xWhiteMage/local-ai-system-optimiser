# Wave: entry 6138 (2026-12-26)

## 6138. production incident documents vllm worker rss growing steadily through rpc broadcast deserialization leaks around 100 mib per window making engine memory aging a production reality requiring restart policy — production incident — https://github.com/vllm-project/vllm/issues/43639

- Grade: B+ (production incident)
- Bucket: measurement-evidence. Memory aging evidence replicated in production: even mature engines leak making long running serving require memory management strategy — aging evidence hardened.
