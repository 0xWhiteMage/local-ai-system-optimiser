# Wave: entry 4530 (2026-12-26)

## 4530. prefill throughput saturates at about 180 tokens per millisecond when batch times length reaches 512 making even a single long request sufficient to saturate gpu compute — measurement — https://arxiv.org/pdf/2308.16369v1.pdf

- Grade: A- (peer-reviewed measurement, OSDI)
- Bucket: serving. The prefill saturation exact: compute is fully utilized at 512 total tokens making batching prefill useless beyond minimal length — prefill saturates at 512 tokens. Single request enough. Batching no help.
