# Wave: entry 3735 (2026-12-26)

## 3735. attention sink tokens functionally carry head output through a catch-tag-release mechanism with output variance concentrated in the sink tag subspace: sinks are load-bearing not vestigial — measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/77cd5a17edf97293eab706caf9bfee39-Paper-Conference.pdf

- Grade: A+ (peer-reviewed measurement)
- Bucket: kv-cache. The attention-sink mechanism quantified across model families: evicting sink tokens removes the subspace the head output lives in explaining why eviction destroys generation — sink retention is mechanically necessary not heuristically useful. Learned eviction policies rediscover sink retention without explicit design. Cache eviction must preserve structural tokens.
