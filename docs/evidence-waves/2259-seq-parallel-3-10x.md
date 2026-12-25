# Wave: entry 2259 (2026-12-25)

## 2259. sequence parallelism delivers 3-10x speedup over flash attention for long context: attention distribution is the long-context scaling lever — comparative measurement — https://arxiv.org/pdf/2502.12085
- Grade: A- (comparative measurement)
- Bucket: serving-config. The long-context compute scaling evidence: single-device attention hits a wall that sequence parallelism breaks. But these are multi-gpu datacenter techniques — for single-node local inference the lesson is that long-context cost is superlinear and architectural, not tunable away. Context-length decisions are capacity decisions.
