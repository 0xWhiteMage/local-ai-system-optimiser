# Wave: entry 4281 (2026-12-26)

## 4281. kv cache memory demand grows linearly with context length while attention arithmetic intensity is invariant to batch size: batching cannot help attention memory scaling — measurement — https://arxiv.org/html/2609.30854

- Grade: A- (controlled measurement)
- Bucket: serving. The attention scaling limitation documented: attention memory demand scales with batch exactly as compute does making batching useless for attention memory — attention is batch-invariant. Memory scales linearly. No batching escape.
