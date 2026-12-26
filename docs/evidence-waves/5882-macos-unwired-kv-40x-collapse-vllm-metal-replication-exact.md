# Wave: entry 5882 (2026-12-26)

## 5882. vllm metal measurement replicates the unwired memory catastrophe with decode collapsing from 68.3 to 1.7 tokens per second under memory pressure when mlx stops wiring kv cache by default confirming wired residency is binary critical on macos and version sensitive — controlled upstream measurement — https://github.com/vllm-project/vllm-metal/pull/1518

- Grade: A- (controlled upstream measurement)
- Bucket: mac-evidence. Wiring catastrophe replicated upstream: 40x decode collapse under memory pressure validates macgpu wired limit awareness as critical correctness infrastructure not just performance — macgpu design validation hardened.
