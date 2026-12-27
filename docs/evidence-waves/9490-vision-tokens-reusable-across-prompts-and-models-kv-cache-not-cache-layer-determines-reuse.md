# Wave: entry 9490 (2026-12-26)

## 9490. VLM serving caching analysis: vision tokens are small enough to retain for many concurrent users and reusable across both prompts and models, while KV caches scale poorly because they are too large to retain, difficult to reuse across prompts, and tied to a single model — the cache layer chosen determines the reuse scope, so caches managed in isolation forgo cross-model and cross-prompt reuse that intermediate representations permit. https://arxiv.org/abs/2612.40534

- Grade: B+
- Bucket: memory-hierarchy
