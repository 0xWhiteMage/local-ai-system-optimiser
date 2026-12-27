# Wave: entry 9285 (2026-12-26)

## 9285. FCFS admission leaves substantial GPU memory unused while requests wait — memory often still holds the prefix KV a waiting request needs; run-ahead speculative decoding lets waiting requests make progress by drafting with partial KV on GPU and periodically verifying against full KV in CPU memory — speculation as a waiting-time filler, not just a latency optimization. https://arxiv.org/abs/2612.31797

- Grade: A-
- Bucket: speculation
