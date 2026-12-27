# Wave: entry 9586 (2026-12-26)

## 9586. World-model serving analysis: workloads that roll back to arbitrary past states to evaluate alternative actions face a three-way trade-off in existing systems — retaining historical KV exhausts memory within seconds of video, replaying from checkpoints costs latency scaling with history depth, and approximate compaction or re-encoding introduces compounding drift where each approximation compounds on the previous one; exact state restoration is achievable with latency independent of history depth only through careful system design. Approximate state reuse is not a correctness-preserving option wherever execution revisits prior states. https://arxiv.org/abs/2612.40198

- Grade: B+
- Bucket: correctness-validation
