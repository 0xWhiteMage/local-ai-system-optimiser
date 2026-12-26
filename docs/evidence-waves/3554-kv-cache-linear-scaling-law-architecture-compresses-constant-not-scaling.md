# Wave: entry 3554 (2026-12-26)

## 3554. kv cache grows strictly linearly in context length at 327kb per token for llama-3-70b crossing one h100 at 244k context: gqa mqa and mla compress the constant but not the scaling law — analysis — https://arxiv.org/pdf/2609.30854

- Grade: A- (peer-reviewed analysis)
- Bucket: kv-cache. The kv memory wall formalized: no attention variant escapes linear context growth — million-token contexts need hundreds of gigabytes per sequence regardless of architecture. Capacity ceilings are context-length ceilings. Memory optimization compresses constants while the scaling law sets the trajectory.
